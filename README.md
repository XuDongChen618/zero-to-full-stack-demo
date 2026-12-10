# 文字实验室

一个中文文本分析小工具：输入一段话，给出情感倾向评分和全文拼音，并把每次分析的结果存下来，各人只看得到自己的那一份。

零到全栈课程的贯穿项目。

## 技术栈

- **前端**：Next.js（静态导出）＋ React
- **后端**：FastAPI ＋ uvicorn
- **分析**：snownlp（情感）、pypinyin（注音）
- **存储**：SQLite（WAL 模式）
- **线上**：Nginx ＋ systemd

## 本地跑起来

需要：Node.js 18+、Python 3.10+

### 后端

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
fastapi dev
```

`fastapi dev` 启动的是 uvicorn 的开发模式，默认监听 `127.0.0.1:8000`。开发模式下 uvicorn 会自动开启 `--reload`，改完 Python 文件后进程会自动重启。**不要在生产环境用 `fastapi dev`**，它的自动重载和调试信息不适合公网。

### 前端（另开一个终端）

```bash
npm install
cp .env.example .env.local
npm run dev
```

`npm run dev` 启动的是 Next.js 的开发服务器，默认 `http://localhost:3000`。开发模式下 Next.js 会做按需编译，第一次访问某个页面可能稍慢，之后走缓存。

---

## 部署到服务器

前提：服务器上已装好 Python 3.10+、Node.js 18+ 和 Nginx。

### 1. 拉取代码

```bash
cd ~/zero-to-tech
git pull
```

服务器上第一次拿代码用 `git clone git@github.com:用户名/仓库名.git`，`clone` 会自动把 `origin` 配好。之后更新才用 `git pull`。

### 2. 前端：装依赖、写配置、构建

```bash
npm install
cp .env.example .env.production
npm run build
```

`npm run build` 的产物在 `out/` 目录（Next.js 静态导出的默认输出位置）。`.env.production` 里的 `NEXT_PUBLIC_API_BASE_URL` 线上留空，前端代码会走相对路径 `/api/...`，由 Nginx 转发给后端。

**一个容易忽略的点**：`npm install` 在服务器上跑的时候，`NODE_ENV` 默认可能不是 `production`，导致 devDependencies 也被装进去。如果服务器磁盘紧张，可以用 `npm install --omit=dev`，但前提是构建工具（TypeScript、Next.js CLI）本身在 dependencies 里，或者你确认 build 阶段不需要 devDependencies。最稳妥的做法是本地构建、把 `out/` 传到服务器，或者在服务器上保留完整的 node_modules。

### 3. 后端：建环境、装依赖、写配置

```bash
cd backend
python3 -m venv --prompt=zero-to-tech .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

`--prompt=zero-to-tech` 让虚拟环境激活后终端提示符显示 `(zero-to-tech)` 而不是 `(.venv)`，方便确认当前在哪个环境里。这个参数只在创建时生效，已有环境想改需要重建或手动改 `pyvenv.cfg` 里的 `prompt`。

### 4. 后端：委托给 systemd

新建 `/etc/systemd/system/zero-backend.service`：

```ini
[Unit]
Description=zero-to-tech backend
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/zero-to-tech/backend
EnvironmentFile=/home/ubuntu/zero-to-tech/backend/.env
ExecStart=/home/ubuntu/zero-to-tech/backend/.venv/bin/fastapi run --host 127.0.0.1
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

和原始 README 相比，这里加了三处：

- **`After=network.target`**：让 systemd 等网络就绪后再启动服务。虽然 `127.0.0.1` 是回环地址不依赖外部网络，但加上更稳妥，也便于以后如果改成监听 `0.0.0.0` 或依赖数据库时不踩坑。
- **`EnvironmentFile=`**：把 `.env` 显式传给 systemd。`.env` 文件里的格式必须是 `KEY=VALUE`，**不能写 `export`**。systemd 不解析 shell 语法，`export ALLOWED_ORIGINS=...` 会被当成一个键名是 `export ALLOWED_ORIGINS` 的变量，实际变量拿不到值。
- **`RestartSec=3`**：崩溃后等 3 秒再拉起，避免进程因为端口占用或配置错误疯狂重启、刷爆日志。

**`WorkingDirectory` 为什么不能省**：FastAPI 应用里如果用相对路径读 `.env`、写 SQLite 数据库文件，相对的就是这个目录。不设的话 systemd 默认用 `/`，你的 `backend/.env` 和 `app.db` 都会找不到。可以用 `ExecStartPre=/bin/sh -c 'pwd; ls -la'` 临时在启动前打印当前目录来排查。

写完之后：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now zero-backend
sudo systemctl status zero-backend
```

`daemon-reload` 不能省——你改了 `.service` 文件但不 reload，systemd 用的还是旧的缓存配置。`enable --now` 等价于 `enable` 加 `start`，一次做完开机自启和立即启动。

### 5. Nginx：静态文件 ＋ `/api/` 反向代理

编辑 `/etc/nginx/sites-enabled/default`：

```nginx
server {
    listen 80 default_server;
    server_name _;

    root /home/ubuntu/zero-to-tech/out;
    index index.html;

    location / {
        try_files $uri $uri.html $uri/ =404;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**`proxy_pass` 末尾不加斜杠的原因**：`location /api/` 匹配 `/api/` 前缀，`proxy_pass http://127.0.0.1:8000` 不带 URI 部分时，Nginx 把**完整的原始请求路径**（包括 `/api/`）原样转给后端。FastAPI 收到的路径就是 `/api/profile`。如果写成 `proxy_pass http://127.0.0.1:8000/;`（带斜杠），Nginx 会把匹配到的 `/api/` 替换成 `/`，后端收到的路径变成 `/profile`，路由就对不上了。

**`try_files $uri $uri.html $uri/ =404` 和 SPA 回退的区别**：Next.js 静态导出把每个路由生成成独立的 `.html` 文件。请求 `/about` 时，`out/about` 不存在，`$uri.html` 命中 `out/about.html`。而 React Router 的 SPA 用 `try_files $uri $uri/ /index.html`，把所有未匹配路径回退到 `index.html` 由前端路由处理。两者不能混用——Next.js 静态导出用 SPA 回退会导致本该 404 的页面返回首页内容。

改完配置：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t` 只查语法，不查 `root` 路径是否存在、`proxy_pass` 目标是否可达。但语法错是配置崩溃最常见的原因，先过这一关。

### 6. 安全组 / 防火墙

只放行 **22（SSH）** 和 **80（HTTP）**。**8000 不要放行**。FastAPI 用 `--host 127.0.0.1` 启动，只监听回环地址，外部无法直连。Nginx 的反向代理在服务器内部把请求转给 `127.0.0.1:8000`，外部只看到 80。

如果你以后上了 HTTPS，放行 443，80 保留用于 certbot 验证和重定向。

### 7. 验证

```bash
curl localhost/api/profile
```

服务器本机 curl 走的是 `127.0.0.1:80`，Nginx 收到 `/api/profile` 后转发给后端。浏览器访问 `http://服务器IP`，做一次分析、看一眼历史记录。换个无痕窗口再试，两边的历史应该互相看不到。

---

## 日常发布

```bash
cd ~/zero-to-tech
git pull

npm run build
sudo systemctl restart zero-backend
```

前端改了才需要 `npm run build`，后端改了才需要 `restart`。两个都改了就都执行。`git pull` 之后如果 `package.json` 或 `requirements.txt` 有变化，对应的 `npm install` 或 `pip install` 也要跑。

---

## 常用运维命令

```bash
sudo systemctl status zero-backend
sudo systemctl restart zero-backend
sudo systemctl stop zero-backend
journalctl -u zero-backend -f
journalctl -u zero-backend -n 50
journalctl -u zero-backend --since "10 minutes ago"

sudo nginx -t
sudo systemctl reload nginx
sudo tail -f /var/log/nginx/error.log
```

`journalctl -u zero-backend -f` 实时跟踪日志，Ctrl+C 退出。`--since` 按时间过滤，排查“刚才那次请求为什么 500”时比翻 50 行更精准。Nginx 的错误日志在 `/var/log/nginx/error.log`，访问日志在 `/var/log/nginx/access.log`。

---

## 配置说明

配置文件不进 Git，照着 `.env.example` 建。

### 前端

开发用 `.env.local`，生产构建用 `.env.production`。

| 键 | 说明 | 本地 | 线上 |
|---|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | 后端接口地址 | `http://localhost:8000` | **留空** |

`NEXT_PUBLIC_` 前缀的变量会在**构建时**被内联进前端代码。改了这个值需要重新 `npm run build`，不是重启 Nginx 就能生效的。

### 后端

`backend/.env`：

| 键 | 说明 | 本地 | 线上 |
|---|---|---|---|
| `ALLOWED_ORIGINS` | 允许跨源访问的前端地址 | `http://localhost:3000` | `http://服务器IP` |

线上前后端同源（都是 `http://服务器IP`），浏览器不会触发 CORS。但 FastAPI 的 CORS 中间件仍然需要配置，因为如果以后加了子域名或从其他源调用 API，没有配置就会被浏览器拦截。`localhost` 和 `127.0.0.1` 在浏览器眼里是两个不同的源，本地开发时你实际访问前端用的哪个，`ALLOWED_ORIGINS` 就写哪个。

---

# 零到全栈

按“零到全栈”8 个模块的课程顺序组织。每个模块先回答该阶段“不得不解决的那个问题”，再补充关键命令、配置或最小代码片段。命令以 Ubuntu 服务器 + 本地终端为环境，占位符使用时替换成自己的值。不罗列所有参数，只保留“能跑通、能理解为什么这样写”的最小集合。

---

## 模块 1｜开场与准备：先接受“不写代码”这件事

### Q1：AI 已经会写代码了，为什么还要学全栈？

因为要解决的问题变了。代码不再是稀缺品，**判断 AI 给的代码对不对、放在哪里、怎么跑起来、出问题先查哪一层**才是稀缺品。这门课的结果承诺是“做出一个完整结果”，而不是“懂很多概念”——最终交付的是一个真实可运行、可访问、可上线的全栈网站。

### Q2：这个“完整结果”具体长什么样？

一个属于你自己的真实全栈网站，包含两部分：一个**个人主页**和一个**文字实验室**。它需要有前端页面、后端接口、真实交互，能在本地运行，能部署到云服务器，能绑定域名，能通过 HTTPS 访问。整条路径是“本地开发 → 联调 → 部署 → 上线”。

### Q3：8 个模块的整体分工是什么？

模块 1 和 8 是聊天类模块。真正与技术相关的是**模块 2 到模块 7**：模块 2 建立最小技术地图；模块 3 做出第一个静态前端结果并用 Git 管理；模块 4 把前端升级成现代工程；模块 5 引入后端与 API；模块 6 让数据真正存下来；模块 7 部署到公网。

---

## 模块 2｜最小技术地图：先摸到“别人的电脑”

### Q4：“会用软件”和“会在电脑里工作”有什么区别？

图形界面操作的是**图标**，你点的是“某个应用”；终端操作的是**路径和命令**，你直接面对的是文件系统本身。服务器没有桌面，只能用终端对话。这个区分是后面所有服务器操作的前置体感。

### Q5：互联网是怎么工作的？用一条最短的线串起来。

**浏览器 → DNS 解析域名得到 IP → 向该 IP 的某个端口发请求 → 服务器上的程序处理并返回响应 → 浏览器渲染**。

域名只是让人不用记 IP 的翻译层。DNS 做的事情就是把域名翻译成 IP 地址。服务器就是那台一直在等请求的机器。**端口**是同一台机器上区分不同服务的数字标识——一个程序监听 8000，另一个监听 80，互不干扰。

### Q6：这一模块的实际操作是什么？

租一台 Ubuntu 云服务器，用终端连上去。这一步之后，“本地”和“公网”之间的墙第一次被摸到。

### Q7：SSH 密钥对怎么生成？两个文件分别是什么？

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

`-t ed25519` 指定密钥类型（比 RSA 更现代、更短），`-C` 是注释，通常写邮箱方便识别。执行后一路回车（口令可以留空），会在 `~/.ssh/` 下生成两个文件：

- `~/.ssh/id_ed25519` —— **私钥**，绝对不能泄露，不复制给任何人，不上传到服务器，不提交进 Git。
- `~/.ssh/id_ed25519.pub` —— **公钥**，放到目标服务器上的那个文件。

如果用 RSA，命令是 `ssh-keygen -t rsa -b 4096 -C "邮箱"`，生成的是 `id_rsa` 和 `id_rsa.pub`。`-b 4096` 指定密钥长度，RSA 需要显式指定，ed25519 不需要。

### Q8：公钥怎么放到服务器上？

推荐用 `ssh-copy-id`：

```bash
ssh-copy-id root@你的服务器IP
```

它会自动把公钥追加到服务器上的 `~/.ssh/authorized_keys`，并处理好权限。手动方式：

```bash
cat ~/.ssh/id_ed25519.pub | ssh root@你的服务器IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**`authorized_keys` 的权限必须是 600**（只有所有者可读写），`.ssh` 目录必须是 700。权限太宽 SSH 会拒绝使用，而且报错信息往往不直接说“权限错了”，只说“Permission denied”，容易误判成密钥配错。

### Q9：配好公钥之后，怎么连服务器？

```bash
ssh root@你的服务器IP
ssh -p 2222 root@你的服务器IP   # 非默认端口
```

首次连接提示确认主机指纹，输入 `yes`。这个指纹存在 `~/.ssh/known_hosts` 里，以后连同一台机器会比对。如果服务器重装过，指纹变了，SSH 会警告并拒绝连接，需要手动删除 `known_hosts` 里的旧条目。

### Q10：GitHub 上的 SSH 公钥和服务器上的公钥是同一套吗？

可以用同一对。把 `~/.ssh/id_ed25519.pub` 的内容粘贴到 GitHub 的 **Settings → SSH and GPG keys** 即可。`git push` 走 SSH 时用的就是这把钥匙。

### Q11：服务器上要从 GitHub 拉代码，需要再生成一套密钥吗？

需要。**谁发起连接，谁持有私钥**。服务器作为客户端去连 GitHub，就要在**服务器上**生成密钥对，把服务器上的公钥加到 GitHub 账户。本地那对密钥负责“本地 → 服务器”和“本地 → GitHub”，不覆盖“服务器 → GitHub”。

---

## 模块 3｜前端基础与 Git：第一个“可见结果”，加上第一次存档

### Q12：HTML / CSS / JS 为什么要拆成三个文件？

**所有东西堆在一起的时候，麻烦还不够明显。拆开了，才能看清各自是什么**。

- HTML 回答“**这是什么**”（结构）。
- CSS 回答“**长什么样**”（样式）。
- JS 回答“**做什么**”（行为）。

拆开不是“规范要求多此一举”，而是让你在代码还小的时候就建立**边界意识**：一段逻辑应该放在哪里，它属于哪一层的问题。

### Q13：Git 到底在管理什么？

Git 管理的是**代码的“存档点”**。三个本地区域：

- **工作目录**：你正在编辑的文件。
- **暂存区**：中间层。`git add` 把准备进入下次提交的内容放进去。**未暂存的修改不会进入这次提交**。
- **本地仓库**：`git commit` 之后，暂存区里的内容变成一条永久存档。

### Q14：暂存区为什么存在？

因为“你改了什么”和“**这次想提交什么**”不总是同一件事。你可以在一天结束时提交一个**已经完成的工作版本**，而不把写到一半的文件也卷进去。暂存区让你在混乱的修改中划出一条干净的提交边界。

### Q15：`git add` 等于“上传到 GitHub”吗？

**不等于。** `git add` 只是把改动放进本地暂存区。上传到远程仓库的是 `git push`。完整链路：

工作区 → `git add` → 暂存区 → `git commit` → 本地仓库 → `git push` → 远程仓库。

### Q16：本地项目从零推到 GitHub，完整顺序是什么？

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin git@github.com:你的用户名/你的仓库名.git
git push -u origin main
```

`git remote add origin` 给远程仓库起一个本地别名 `origin`，并记住地址。`-u` 把本地 `main` 和远程 `origin/main` 绑定，之后直接 `git push` 就行。

**一个细节**：`git init` 之后默认分支名可能是 `master` 也可能是 `main`，取决于 Git 版本和配置。`git push -u origin main` 如果报错说分支不存在，先 `git branch -M main` 重命名当前分支。

### Q17：日常改动的推送顺序是什么？

```bash
git add .
git commit -m "描述这次改了什么"
git push
```

远程有更新时先 `git pull origin main` 拉下来合并，再推送。

### Q18：本地仓库和远程仓库是什么关系？

远程仓库是**托管在别处的一份仓库副本**。`origin` 只是默认别名，不是“GitHub 本身”。`git pull` 把远程的新提交取下来并合并到你当前分支。

### Q19：服务器上的代码怎么和 Git 仓库关联？

服务器上通常**不做 `git remote add`**，因为服务器是从远程拉，不是往远程推。用 `git clone`：

```bash
cd /var/www
git clone git@github.com:你的用户名/你的仓库名.git 项目目录名
```

`clone` 会自动建好 `origin`。之后更新：

```bash
cd /var/www/项目目录名
git pull origin main
```

服务器上检出的应该是 `main` 这类正式分支，不要把开发分支部署到公网。

### Q20：第一次把静态页面放上服务器，走了哪条路？

SSH 登入服务器 → `git clone` 拿到代码 → Nginx 把静态文件发给公网。这一阶段的 Nginx 只承担**静态文件服务器**的角色。

---

## 模块 4｜现代前端：从“页面”变成“工程”

### Q21：为什么项目一大，原生三件套就不够了？

因为缺乏**边界**。一段逻辑放在哪里、它依赖谁、谁不该知道它——没有约定，所有东西会互相渗透。**模块化**首先是结构自觉，然后才是 `import/export` 的语法。

### Q22：Node.js 到底是什么？为什么前端项目需要它？

Node.js 是 **JavaScript 运行时**，让 JS 可以脱离浏览器执行。前端项目需要 Node.js，是因为**构建工具本身是跑在 Node.js 上的程序**——Vite、Next.js CLI 都需要 Node.js 才能启动。

### Q23：npm 在管什么？`package.json`、`node_modules` 分别是什么？

- **`package.json`**：项目的清单，记录声明了哪些依赖、脚本命令是什么。
- **`node_modules/`**：`npm install` 之后依赖代码实际被放进去的文件夹。

`node_modules` **通常不进入 Git 仓库**。别人拿到你的项目后，根据 `package.json` 重新 `npm install` 就能复原环境。你存档的是“我依赖了什么”，不是“依赖的代码本身”。

**`package-lock.json` 和 `package.json` 的区别**：`package.json` 写的是版本**范围**（比如 `^14.0.0`），`package-lock.json` 锁定的是**实际安装的精确版本**和完整的依赖树。`package-lock.json` **应该进 Git**，它保证不同机器、不同时间 `npm install` 得到完全一致的依赖版本。

### Q24：用 Vite 起一个 React 项目，命令是什么？

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

`-D`（`--save-dev`）用在安装**只在开发阶段需要**的工具上：

```bash
npm install -D vite
```

它写进 `devDependencies`。Vite 本身在部署时不需要跟着上线，因为 `npm run build` 产出的 `dist/` 已经是浏览器能用的静态文件。

### Q25：Vite 是什么？它负责哪些事？

Vite 是**前端构建工具**，把开发服务器、模块编译、热更新（HMR）和生产打包组合在一起。它的角色是“翻译和搬运”：浏览器看不懂 `.tsx`、`.scss`、模块化源码，Vite 把它们转成浏览器能执行的产物。

### Q26：Vite 的“热更新”（HMR）到底在更新什么？

HMR 通过原生 ESM 在浏览器中**只更新被修改的那个模块**，而不是整页刷新。Vite 的 HMR 依靠模块声明自己“接受更新”来划定 **HMR 边界**，边界内的模块负责用新的导出内容更新自己。

学生视角：热更新的意义不在于“快”，而在于**它让“改代码 → 看结果”的反馈回路短到几乎消失**。反馈回路越短，你越敢做小步修改，越容易建立因果关系。

### Q27：Vite 和 Next.js 是什么关系？是替代吗？

**不是替代，是分层。** Vite 是**构建工具**，Next.js 是**应用框架**，处在 Vite 的上一层。

- Vite 解决“**怎么把源码变成浏览器能跑的代码**”。
- Next.js 解决“**一个真实应用需要但 React 本身不提供的东西**”：路由、服务端渲染、数据获取、代码分割、约定式项目结构。

选择逻辑：**纯客户端 SPA，Vite + React 就够；需要 SSR、路由和更完整的生产结构，才引入 Next.js**。

### Q28：Next.js 项目的命令有什么区别？

```bash
npx create-next-app@latest my-app
cd my-app
npm run dev
```

Next.js 自己管理路由、构建和开发服务器，不需要单独安装或配置 Vite。

**`npx` 和 `npm` 的区别**：`npx` 运行一个包的可执行文件，如果本地没装会临时下载。`create-next-app` 是一次性脚手架工具，用 `npx` 跑完就不需要保留在依赖里。

### Q29：React 的“组件思维”到底改变了什么？

从“**手动操作页面上的每一个元素**”变成“**界面是状态的函数**”。

React 的核心更新路径：状态（state）变化 → 重新执行组件的渲染 → 生成新的虚拟 DOM → 与上一次 Diff → 只把真正变化的差异应用到真实 DOM。组件的状态是**隔离的**，React 根据组件在 UI 树中的位置来追踪哪份状态属于哪个组件。

**一个容易忽略的点**：React 的 state 更新是**异步批处理**的。你在一次事件处理里调用两次 `setCount(count + 1)`，如果直接依赖 `count` 的当前值，两次拿到的都是旧值，最终只加 1 而不是 2。需要基于上一次 state 计算时，用函数式更新：`setCount(prev => prev + 1)`。

---

## 模块 5｜初识后端：前端开始“要东西”了

### Q30：API 是什么？

API 是前端和后端之间**“要东西”和“送东西”的那套约定**。一次 API 调用就是 **请求 → 后端处理 → 响应** 的完整过程。你不需要知道后端用什么语言、跑在哪台机器上，只需要知道“向这个地址、用这个方法、带这些数据，就能拿到那个格式的结果”。

### Q31：为什么要先“手搓 API”，再用 FastAPI？

手搓的目的是**看清 HTTP 本身**：请求里有什么（方法、路径、头部、体）、响应里有什么（状态码、头部、体）。手搓之后再用 FastAPI 重写，才能具体地看到框架替你省掉了什么：路由解析、请求体解析、响应序列化、状态码管理、错误处理。

### Q32：HTTP 状态码在说什么？

**200–299 成功**（200 是默认的 “OK”）；**400–499 客户端错误**（404 找不到、422 请求体无法处理）；**500 段服务端错误**。FastAPI 允许在路由上声明期望的状态码，也允许在异常路径上返回不同的状态码。

状态码是**后端告诉前端“这次请求发生了什么”的第一层信号**。前端拿到 4xx 和 5xx 应该走不同的处理逻辑。

### Q33：CORS 到底在挡什么？

浏览器有一个安全模型：**前端和后端在浏览器眼里是两个不同的“源”**（协议、域名、端口任一不同即不同源）。默认情况下，一个源的 JS 不允许随意读取另一个源的响应。

CORS 不是“前端的问题”，而是**浏览器要求后端明确声明“我允许哪些源来读我”**。

### Q34：FastAPI 的 CORS 配置到底写在哪里？

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**关键点**：
- `allow_origins` 必须是**协议 + 域名 + 端口**的精确写法。`localhost` 和 `127.0.0.1` 是两个不同的源。
- 如果 `allow_credentials=True`，`allow_origins` **不能写 `"*"`**，必须显式列出具体的源。
- **中间件顺序**：`CORSMiddleware` 应该是第一个添加的中间件。FastAPI 的中间件是栈式结构，最后添加的最外层。如果 CORS 中间件不是最外层，其他中间件提前返回的响应（比如错误响应）不会带上 CORS 头，浏览器仍然会报跨域错误。

### Q35：CORS 的“预检请求”（preflight）是什么？

对于非简单请求，浏览器先发一个 **OPTIONS 请求**，问服务器：“你允许哪些来源、哪些方法、哪些请求头？”这个预检请求**不会携带真实的业务凭证**。预检通过后，浏览器才发真正的请求。

**一个常见的误判**：浏览器报 CORS 错误，不一定是 CORS 配置错了。如果后端接口本身返回了 500，这个错误响应如果没有带 CORS 头，浏览器会显示 CORS 错误，但根源是后端接口炸了。先看后端日志，再看 CORS 配置。

### Q36（补充）：Nginx 到底是什么？

Nginx（读作 “engine x”）是一个 **HTTP 服务器、反向代理服务器、内容缓存和负载均衡器**。它在架构上是 **master 进程 + 多个 worker 进程** 的模型：master 读取配置、管理 worker；worker 以非特权用户身份运行，实际处理请求。这个设计让 Nginx 可以在不中断服务的情况下重新加载配置。

在你的项目里，Nginx 同时承担三个角色：
1. **静态文件服务器**：`root /home/ubuntu/zero-to-tech/out` 直接从磁盘读文件返回。
2. **反向代理**：`location /api/` 把请求转发给 `127.0.0.1:8000`。
3. **TLS 终结**（上线 HTTPS 后）：证书装在 Nginx 上，浏览器到 Nginx 加密，Nginx 到后端明文。

### Q37（补充）：Nginx 的配置文件谁管谁

**`/etc/nginx/nginx.conf`** 是主配置，Nginx 启动时真正读取的入口。它包含全局设置、`events` 块、`http` 块，以及关键的 **`include` 指令**：

```nginx
include /etc/nginx/conf.d/*.conf;
include /etc/nginx/sites-enabled/*;
```

**`sites-available/`** 存放所有可用站点的配置，但**不等于生效**。**`sites-enabled/`** 存放实际启用的站点，里面的文件通常是指向 `sites-available/` 的**符号链接**。删掉 `sites-enabled/` 里的链接 = 停用站点，原配置不动。

**`conf.d/`** 存放补充性的全局片段，被 `nginx.conf` 自动 `include`。和 `sites-enabled/` 的区别：前者放完整的 `server` 块（一个站点），后者更常用于放跨站点共享的片段（SSL 公共参数、gzip、安全头）。

**`mime.types`** 是一个映射表，告诉 Nginx 什么扩展名对应什么 `Content-Type`。没有它，浏览器可能把 CSS 当纯文本、JS 当下载。

---

## 模块 6｜让数据留下来：从文件到数据库，再到“认出同一个人”

### Q38：为什么文件存数据会“撑不住”？

不是因为文件不能写，而是随着需求增长，**并发、查询、一致性**这三件事会逐一暴露。文件方案在单用户、读多写少、数据量小的时候可能够用。但多用户同时写入、按条件快速检索、保证一次操作的原子性——这些需求出现时，文件的短板就变成故障。

### Q39：SQLite 和 PostgreSQL 的区别是什么？

SQLite 是**嵌入式数据库**，数据就在一个文件里。优势是零运维、单文件、备份就是拷贝。限制是**写并发能力弱**，单写入者。

PostgreSQL 是独立的数据库服务，在并发控制、稳定性、扩展性上更适合面向公网的多用户应用。课程先在 SQLite 上做，是因为开发和 MVP 阶段零成本让你把精力放在业务逻辑上；上公网面对真实并发时，再迁移。

### Q40（补充）：SQLite 的 WAL 模式是什么，为什么你的项目应该开

默认的 SQLite 使用 **rollback journal**：写操作时，先把原始数据备份到 journal 文件，改数据库，提交时删 journal。这个过程中**写会阻塞读，读也会阻塞写**。

**WAL（Write-Ahead Logging）** 模式改变这个机制：写操作追加到独立的 `-wal` 文件，读操作继续读主数据库文件。**读写可以并发**，写不阻塞读，读不阻塞写。代价是：需要定期 checkpoint 把 WAL 文件的内容合并回主数据库，否则 WAL 文件会膨胀，读性能下降。

开启方式（在 SQLite 连接上执行一次，设置是持久的）：

```sql
PRAGMA journal_mode=WAL;
```

在你的文字实验室场景下，多个用户同时分析、同时写历史记录时，WAL 模式能显著减少“database is locked”错误。如果用的是 SQLAlchemy，可以在引擎创建时设置：

```python
from sqlalchemy import create_engine, event

engine = create_engine("sqlite:///app.db")

@event.listens_for(engine, "connect")
def set_sqlite_pragma(dbapi_connection, connection_record):
    cursor = dbapi_connection.cursor()
    cursor.execute("PRAGMA journal_mode=WAL")
    cursor.close()
```

### Q41（补充）：SQLAlchemy 的 `check_same_thread` 是什么

Python 的 `sqlite3` 驱动默认禁止一个连接在创建它的线程之外的线程中使用。FastAPI 的同步路由可能跑在线程池里，不同请求可能在不同线程上执行，如果不处理，会报 `SQLite objects created in a thread can only be used in that same thread`。

SQLAlchemy 的默认行为是：对**基于文件的 SQLite 数据库**，自动把 `check_same_thread` 设为 `False`，以兼容默认的连接池 `QueuePool`。如果你直接用 `sqlite3` 而不是 SQLAlchemy，需要手动传 `check_same_thread=False` 给 `connect()`。

### Q42：把 SQLite 换成 PostgreSQL，为什么接口可以不动？

因为存储逻辑被隔离在独立的边界后面。`main.py` 里的路由和接口定义不变，改的是 `storage.py` 里的实现。这是“**在不改变外部行为的前提下改变内部结构**”的验证。

用 ORM 时，切换数据库的主要动作往往只是**修改连接字符串**。但如果一开始写了很多 SQLite 专属的原生 SQL（`AUTOINCREMENT`、`datetime` 类型处理），迁移时仍然需要处理方言差异。

### Q43：从 SQLite 导数据到 PostgreSQL，实际执行的命令是什么？

**路径一：手动导出 SQL，修正后导入。**

```bash
sqlite3 your_database.db .dump > sqlite_export.sql
```

把 SQLite 特有的语法（`AUTOINCREMENT`）和类型差异手动调整为 PostgreSQL 兼容的写法，再：

```bash
psql -U 用户名 -d 数据库名 -f sqlite_export.sql
```

**路径二：`pgloader` 自动迁移。**

```bash
pgloader sqlite:///path/to/your_database.db \
  postgresql://用户名:密码@主机:端口/数据库名
```

**注意**：`pg_dump` 是 **PostgreSQL 专属**的导出工具，不能读 SQLite 的 `.db` 文件。迁移的第一步不要用它。

### Q44：HTTP 是无状态的，“无状态”到底是什么意思？

**每个请求都是独立的，服务器不会自动记住上一个请求发生了什么**。你点一下、再点一下，服务器在协议层面把这两次点击当作两个互不相关的事件。

### Q45：cookie 和 session 是怎么配合“骗过”无状态的 HTTP 的？

服务器在响应中通过 `Set-Cookie` 把一个 **`session_id`** 交给浏览器；浏览器之后的每次请求自动带回这个 cookie；服务器用 `session_id` 查找