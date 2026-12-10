# 文字实验室

一个中文文本分析小工具：输入一段话，给出情感倾向评分和全文拼音，
并把每次分析的结果存下来，各人只看得到自己的那一份。

零到全栈课程的贯穿项目。

## 技术栈

- 前端：Next.js（静态导出）＋ React
- 后端：FastAPI ＋ uvicorn
- 分析：snownlp（情感）、pypinyin（注音）
- 存储：SQLite
- 线上：Nginx

## 本地跑起来

需要：Node.js 18+、Python 3.10+

**后端**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # 按下面「配置说明」填好
fastapi dev                   # → http://localhost:8000
```

**前端**（另开一个终端）

```bash
npm install
cp .env.example .env.local    # 按下面「配置说明」填好
npm run dev                   # → http://localhost:3000
```

## 部署到服务器

前提：服务器上已装好 Python 3.10+、Node.js 18+ 和 Nginx。

**1. 拉取代码**

```bash
cd ~/zero-to-tech
git pull
```

**2. 前端：装依赖、写配置、构建**

```bash
npm install
cp .env.example .env.production   # 按下面「配置说明」填好（线上留空）
npm run build                     # 产物进 out/，由 Nginx 提供服务
```

**3. 后端：建环境、装依赖、写配置**

```bash
cd backend
python3 -m venv --prompt=zero-to-tech .venv   # 首次部署才需要
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # 按下面「配置说明」填好
```

**4. 后端：委托给 systemd**（首次部署才需要）

新建 `/etc/systemd/system/zero-backend.service`：

```ini
[Unit]
Description=zero-to-tech backend

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/zero-to-tech/backend
ExecStart=/home/ubuntu/zero-to-tech/backend/.venv/bin/fastapi run --host 127.0.0.1
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start zero-backend     # 启动
sudo systemctl enable zero-backend    # 开机自启
sudo systemctl status zero-backend    # 看到 active (running) 就对了
```

**5. Nginx：静态文件 ＋ `/api/` 反向代理**（首次部署才需要）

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
        proxy_pass http://127.0.0.1:8000;     # 末尾不要加斜杠

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

**6. 安全组 / 防火墙**

只放行 **22（SSH）** 和 **80（HTTP）**。**8000 不要放行**——后端只监听 `127.0.0.1`，由 Nginx 转发进去。

**7. 验证**

```bash
curl localhost/api/profile        # 服务器本机，注意不带端口
```

浏览器访问 `http://服务器IP`，做一次分析、看一眼历史记录。换个无痕窗口再试，两边的历史应该互相看不到。

## 日常发布

```bash
cd ~/zero-to-tech
git pull

npm run build                          # 前端改了才需要
sudo systemctl restart zero-backend    # 后端改了才需要
```

## 常用运维命令

```bash
sudo systemctl status zero-backend     # 看状态
sudo systemctl restart zero-backend    # 重启
sudo systemctl stop zero-backend       # 停掉
journalctl -u zero-backend -f          # 实时看日志（Ctrl+C 退出）
journalctl -u zero-backend -n 50       # 看最后 50 行

sudo nginx -t                          # 改完 Nginx 配置先验语法
sudo systemctl reload nginx            # 再让它重读
```


## 配置说明

配置文件不进 Git，请照着 `.env.example` 自己建一份。

**前端**：开发用 `.env.local`，生产构建用 `.env.production`

| 键 | 说明 | 本地 | 线上 |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_API_BASE_URL` | 后端接口地址 | `http://localhost:8000` | **留空**——前后端同源，代码里走相对路径 |


**后端**：`backend/.env`

| 键 | 说明 | 本地 | 线上 |
| --- | --- | --- | --- |
| `ALLOWED_ORIGINS` | 允许跨源访问的前端地址，多个用逗号隔开 | `http://localhost:3000` | `http://服务器IP`（不带端口） |


# 零到全栈

**说明**：按“零到全栈”8 个模块的课程顺序组织。每个模块先回答该阶段“不得不解决的那个问题”，再补充关键命令、配置或最小代码片段。命令以 Ubuntu 服务器 + 本地终端为环境，占位符（IP、域名、用户名、路径）使用时替换成自己的值。不罗列所有参数，只保留“能跑通、能理解为什么这样写”的最小集合。


## 模块 1｜开场与准备：先接受“不写代码”这件事

### Q1：AI 已经会写代码了，为什么还要学全栈？

因为要解决的问题变了。代码不再是稀缺品，**判断 AI 给的代码对不对、放在哪里、怎么跑起来、出问题先查哪一层**才是稀缺品。这门课的结果承诺是“做出一个完整结果”，而不是“懂很多概念”——最终交付的是一个真实可运行、可访问、可上线的全栈网站。

### Q2：这个“完整结果”具体长什么样？

一个属于你自己的真实全栈网站，包含两部分：一个**个人主页**（展示技能、项目、介绍）和一个**文字实验室**（体验一次真实的“输入 → 处理 → 返回”链路）。它需要有前端页面、后端接口、真实交互，能在本地运行，能部署到云服务器，能绑定域名，能通过 HTTPS 访问。整条路径是“本地开发 → 联调 → 部署 → 上线”。

### Q3：8 个模块的整体分工是什么？

模块 1 和 8 是聊天类模块，不直接涉及技术操作。真正与技术相关的是**模块 2 到模块 7**：模块 2 建立最小技术地图（电脑、终端、互联网、服务器）；模块 3 做出第一个静态前端结果并用 Git 管理；模块 4 把前端升级成现代工程（Node.js、Vite、React、Next.js）；模块 5 引入后端与 API（Python、HTTP、FastAPI、CORS）；模块 6 让数据真正存下来（文件 → SQLite → 重构 → session/cookie）；模块 7 部署到公网（systemd、Nginx、域名、HTTPS、日志、数据库迁移）。


## 模块 2｜最小技术地图：先摸到“别人的电脑”

### Q4：“会用软件”和“会在电脑里工作”有什么区别？

图形界面操作的是**图标**，你点的是“某个应用”；终端操作的是**路径和命令**，你直接面对的是文件系统本身。服务器没有桌面，只能用终端对话。这个区分是后面所有服务器操作的前置体感——如果你从没在终端里“走到”一个文件面前，SSH 登录服务器时就会一直停留在“我在用一个很极客的工具”这个感觉上，而不是“我在另一台电脑里工作”。

### Q5：互联网是怎么工作的？用一条最短的线串起来。

浏览器看到的页面，**总得先来自某台机器上的某个端口**。域名只是让人不用记 IP 的翻译层。DNS 做的事情就是把域名翻译成 IP 地址，浏览器拿到 IP 和端口之后才能发出请求。服务器就是那台一直在等请求的机器。

最短链路：**浏览器 → DNS 解析域名得到 IP → 向该 IP 的某个端口发请求 → 服务器上的程序处理并返回响应 → 浏览器渲染**。

### Q6：这一模块的实际操作是什么？

租一台 Ubuntu 云服务器，用终端连上去。这一步之后，“本地”和“公网”之间的墙第一次被摸到。服务器、IP、端口这些词从“听过”变成了“我连过的那台机器上真实存在的东西”。

### Q7：SSH 密钥对怎么生成？两个文件分别是什么？

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

`-t ed25519` 指定密钥类型（比 RSA 更现代），`-C` 是注释，通常写邮箱方便识别。执行后一路回车（口令可以留空），会在 `~/.ssh/` 下生成两个文件：

- `~/.ssh/id_ed25519` —— **私钥**，绝对不能泄露，不复制给任何人，不上传到服务器，也不提交进 Git。
- `~/.ssh/id_ed25519.pub` —— **公钥**，就是你要放到目标服务器上的那个文件。

如果用 RSA，命令是 `ssh-keygen -t rsa -b 4096 -C "邮箱"`，生成的是 `id_rsa` 和 `id_rsa.pub`。

### Q8：公钥怎么放到服务器上？

推荐用 `ssh-copy-id`，它会自动把公钥追加到服务器上的 `~/.ssh/authorized_keys`，并处理好权限：

```bash
ssh-copy-id root@你的服务器IP
```

如果 `ssh-copy-id` 不可用，手动方式：

```bash
cat ~/.ssh/id_ed25519.pub | ssh root@你的服务器IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

`authorized_keys` 的权限必须是 **600**（只有所有者可读写），否则 SSH 会拒绝使用它。

### Q9：配好公钥之后，怎么连服务器？

```bash
ssh root@你的服务器IP
# 或指定端口（如果 SSH 没跑在默认的 22）
ssh -p 2222 root@你的服务器IP
```

首次连接会提示确认主机指纹，输入 `yes`。如果密钥配置正确，应该不再询问密码，直接登录。

### Q10：GitHub 上的 SSH 公钥和服务器上的公钥是同一套吗？

可以用同一对密钥。把 `~/.ssh/id_ed25519.pub` 的内容粘贴到 GitHub 的 **Settings → SSH and GPG keys** 里即可。这样 `git push` 走 SSH 时用的也是这把钥匙，不用反复输密码。

### Q11：服务器上后来需要从 GitHub 拉代码，需要再生成一套密钥吗？

需要。**谁发起连接，谁持有私钥**。服务器要拉 GitHub 的代码，就是服务器作为客户端去连 GitHub，所以要在**服务器上**再生成一对密钥，把服务器上的公钥加到 GitHub 账户里。本地那对密钥只负责“本地 → 服务器”和“本地 → GitHub”，不自动覆盖“服务器 → GitHub”。


## 模块 3｜前端基础与 Git：第一个“可见结果”，加上第一次存档

### Q12：HTML / CSS / JS 为什么要拆成三个文件？

**所有东西堆在一起的时候，麻烦还不够明显。拆开了，才能看清各自是什么**。

- HTML 回答“**这是什么**”（结构）。
- CSS 回答“**长什么样**”（样式）。
- JS 回答“**做什么**”（行为）。

拆开不是“规范要求多此一举”，而是让你在代码还小的时候就建立**边界意识**：一段逻辑应该放在哪里，它属于哪一层的问题。

### Q13：Git 到底在管理什么？

Git 管理的是**代码的“存档点”**。三个本地区域的分工：

- **工作目录**：你正在编辑的文件，就是硬盘上看到的那一堆。
- **暂存区**：一个中间层。你改了一个文件，但只想提交其中一部分逻辑，`git add` 把准备进入下次提交的内容放进去。**未暂存的修改不会进入这次提交**，它们继续留在工作目录里。
- **本地仓库**：`git commit` 之后，暂存区里的内容变成一条永久存档。

### Q14：暂存区为什么存在？直接用“提交全部改动”不行吗？

因为“你改了什么”和“**这次想提交什么**”不总是同一件事。暂存区让你在混乱的修改中划出一条干净的提交边界。你可以在一天结束时提交一个**已经完成的工作版本**（暂存区里的内容），而不把写到一半的文件也卷进去。

### Q15：`git add` 等于“上传到 GitHub”吗？

**不等于。** `git add` 只是把改动放进本地暂存区，告诉 Git“这些内容准备进入下一次提交”。**上传到远程仓库的是 `git push`**。完整链路是：

工作区 → `git add` → 暂存区 → `git commit` → 本地仓库 → `git push` → 远程仓库（GitHub）。

### Q16：本地项目从零推到 GitHub，完整顺序是什么？

在本地项目目录里：

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin git@github.com:你的用户名/你的仓库名.git
git push -u origin main
```

`git remote add origin` 是**建立关联**的动作：它给远程仓库起一个本地别名 `origin`，并记住地址。`git push -u origin main` 中的 `-u` 把本地 `main` 分支和远程 `origin/main` 绑定，之后直接 `git push` 就行，不用每次写全。

### Q17：关联之后，日常改动的推送顺序是什么？

```bash
git add .
git commit -m "描述这次改了什么"
git push
```

如果远程有别人的更新，先 `git pull origin main` 拉下来合并，再推送。

### Q18：本地仓库和远程仓库是什么关系？

远程仓库是**托管在别处的一份仓库副本**，可以 push 也可以 pull。`origin` 只是远程仓库的一个默认名字，不是“GitHub 本身”。`git pull` 把远程的新提交取下来并合并到你当前分支。

### Q19：服务器上的代码怎么和 Git 仓库“关联”？

服务器上通常**不做 `git remote add`**，因为服务器不是要往远程推，而是**从远程拉**。在服务器上执行：

```bash
cd /var/www
git clone git@github.com:你的用户名/你的仓库名.git 项目目录名
```

`git clone` 会自动把 `origin` 建好。之后服务器上更新代码就是：

```bash
cd /var/www/项目目录名
git pull origin main
```

如果服务器上生成过密钥并加到了 GitHub，`git pull` 走 SSH 不需要密码。注意**不要把开发分支直接部署到公网**，服务器上检出的应该是 `main` 这类正式分支。

### Q20：第一次把静态页面放上服务器，走了哪条路？

通过 SSH 登入服务器 → `git clone` 拿到代码（或者用其他方式把文件放上去）→ 让 Nginx 把静态文件发给公网。这一阶段的 Nginx 还只承担**静态文件服务器**的角色：外部请求进来，它把硬盘上的文件直接递回去。


## 模块 4｜现代前端：从“页面”变成“工程”

### Q21：为什么项目一大，原生三件套就不够了？

因为缺乏**边界**。一段逻辑放在哪里、它依赖谁、谁不该知道它——没有约定，所有东西会互相渗透。**模块化**要解决的就是这件事：它首先是结构自觉，然后才是 `import/export` 的语法。

### Q22：Node.js 到底是什么？为什么前端项目需要它？

Node.js 是 **JavaScript 运行时**，让 JS 可以脱离浏览器执行。它提供事件循环和非阻塞 I/O。前端项目需要 Node.js，是因为**构建工具本身是跑在 Node.js 上的程序**——Vite 需要 Node.js 才能启动。

### Q23：npm 在管什么？`package.json`、`node_modules` 分别是什么？

npm 是 JavaScript 生态的包管理器。

- **`package.json`**：项目的清单列表，记录你声明了哪些依赖、脚本命令是什么。
- **`node_modules/`**：`npm install` 之后依赖代码实际被放进去的文件夹，Node.js 在解析模块时会到这里查找。

一个容易忽略的点：`node_modules` **通常不进入 Git 仓库**。别人拿到你的项目后，根据 `package.json` 重新 `npm install` 就能复原环境。你存档的是“我依赖了什么”，不是“依赖的代码本身”。

### Q24：用 Vite 起一个 React 项目，命令是什么？`-D` 出现在哪里？

```bash
npm create vite@latest my-app -- --template react
cd my-app
npm install
npm run dev
```

`npm run dev` 启动的是 Vite 的开发服务器。`-D`（`--save-dev`）用在安装**只在开发阶段需要**的工具上，比如：

```bash
npm install -D vite
```

它的作用是写进 `devDependencies`，告诉 npm 这不是产品运行时依赖。Vite 本身在部署时不需要跟着上线，因为 `npm run build` 产出的 `dist/` 已经是浏览器能直接用的静态文件。

### Q25：Vite 是什么？它负责哪些事？

Vite 是**前端构建工具**。它把开发服务器、模块编译、热更新（HMR）和生产打包组合在一起。它的角色是“翻译和搬运”：浏览器看不懂 `.tsx`、`.scss`、模块化的源码，Vite 把它们转成浏览器能执行的产物；开发时提供热更新，生产时产出可部署的构建结果。

### Q26：Vite 的“热更新”（HMR）到底在更新什么？

HMR 通过原生 ESM 在浏览器中**只更新被修改的那个模块**，而不是整页刷新，也不等待完整重建。更具体地说，Vite 的 HMR 并不会真的“替换最初导入的那个模块对象”；它依靠模块声明自己“接受更新”来划定 **HMR 边界**，边界内的模块负责用新的导出内容更新自己。

学生视角：热更新的意义不在于“快”，而在于**它让“改代码 → 看结果”的反馈回路短到几乎消失**。反馈回路越短，你越敢做小步修改，越容易建立因果关系。

### Q27：Vite 和 Next.js 是什么关系？是替代吗？

**不是替代，是分层。** Vite 是**构建工具**，Next.js 是**应用框架（元框架）**，处在 Vite 的上一层。

- Vite 解决“**怎么把源码变成浏览器能跑的代码**”：编译、开发服务器、HMR、打包。
- Next.js 解决“**一个真实应用需要但 React 本身不提供的东西**”：路由、服务端渲染（SSR）、数据获取策略、按路由的代码分割、约定式项目结构。

Next.js 可以使用 Vite 作为构建底座，但开发者面对的是 Next.js 的路由和渲染约定，而不是 Vite 的配置。选择逻辑很简单：**纯客户端 SPA，Vite + React 就够；需要 SSR、路由和更完整的生产结构，才引入 Next.js**。

### Q28：Next.js 项目的命令有什么区别？

```bash
npx create-next-app@latest my-app
cd my-app
npm run dev
```

Next.js 自己管理路由、构建和开发服务器，通常不需要你单独安装或配置 Vite。它和 Vite 不是“二选一安装”的关系——你用 Next.js 时面对的是 Next.js 的约定，Vite 是否存在、用什么底座，由框架内部决定。

### Q29：React 的“组件思维”到底改变了什么？

从“**手动操作页面上的每一个元素**”变成“**界面是状态的函数**”。

React 的核心更新路径是：状态（state）变化 → 重新执行组件的渲染 → 生成新的虚拟 DOM → 与上一次的虚拟 DOM 进行 Diff → 只把真正变化的差异应用到真实 DOM 上。组件的状态是**隔离的**，React 根据组件在 UI 树中的位置来追踪哪份状态属于哪个组件。

学生视角：一开始会不习惯“不直接碰 DOM”，但一旦接受“我描述的是状态，React 负责把它变成界面”，大量手工同步的焦虑会消失。


## 模块 5｜初识后端：前端开始“要东西”了

### Q30：API 是什么？

API 是前端和后端之间**“要东西”和“送东西”的那套约定**。一次 API 调用就是一次 **请求 → 后端处理 → 响应** 的完整过程。你不需要知道后端用什么语言、跑在哪台机器上，只需要知道“向这个地址、用这个方法、带这些数据，就能拿到那个格式的结果”。

### Q31：为什么要先“手搓 API”，再用 FastAPI？

手搓的目的是**看清 HTTP 本身**：请求里有什么（方法、路径、头部、体）、响应里有什么（状态码、头部、体）。如果不手搓一遍，FastAPI 就只是黑盒魔法。手搓之后再用 FastAPI 重写，才能具体地看到框架替你省掉了什么：路由解析、请求体解析、响应序列化、状态码管理、错误处理。

### Q32：HTTP 状态码在说什么？

状态码是响应的三位数字标识。**200–299 是成功**（200 是默认的“OK”）；**400–499 是客户端错误**（比如 404 找不到、422 请求体无法处理）；500 段是服务端错误。FastAPI 允许你在路由上直接声明期望的状态码，也允许在异常路径上返回不同的状态码。

学生视角：状态码不是“装饰”，它是**后端告诉前端“这次请求发生了什么”的第一层信号**。前端拿到 4xx 和 5xx 应该走不同的处理逻辑。

### Q33：CORS 到底在挡什么？

浏览器有一个安全模型：**前端和后端在浏览器眼里是两个不同的“源”**（协议、域名、端口任一不同即不同源）。默认情况下，一个源的 JS 不允许随意读取另一个源的响应。

CORS 不是“前端的问题”，而是**浏览器要求后端明确声明“我允许哪些源来读我”**。FastAPI 的解法是在后端添加 CORS 中间件。

### Q34：FastAPI 的 CORS 配置到底写在哪里？

写在后端应用启动的地方，比如 `main.py`：

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # 前端实际运行的源
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

关键点：`allow_origins` 必须是**协议 + 域名 + 端口**的精确写法。`localhost` 和 `127.0.0.1` 在浏览器眼里是两个不同的源，配置时和你实际访问前端用的地址保持一致。如果 `allow_credentials=True`，`allow_origins` **不能写 `"*"`**，必须显式列出具体的源。

### Q35：CORS 的“预检请求”（preflight）是什么？

对于非简单请求，浏览器会先发一个 **OPTIONS 请求**，问服务器：“你允许哪些来源、哪些方法、哪些请求头？”这个预检请求**不会携带真实的业务凭证**，它的唯一目的就是询问许可。预检通过之后，浏览器才发出真正的请求。


## 模块 6｜让数据留下来：从文件到数据库，再到“认出同一个人”

### Q36：为什么文件存数据会“撑不住”？

不是因为文件不能写，而是随着需求增长，**并发、查询、一致性**这三件事会逐一暴露。文件方案在单用户、读多写少、数据量小的时候可能够用，但一旦出现多用户同时写入，或者需要按条件快速检索、需要保证一次操作的原子性，文件的短板就会变成真实的故障。

课程的设计是**先让你亲手感受到文件不够用**，再引入 SQLite。有了这个感受，数据库才是解决方案，而不是又一个要背的名词。

### Q37：SQLite 和 PostgreSQL 的区别是什么？为什么课程先在 SQLite 上做，最后又要迁到 PostgreSQL？

SQLite 是**嵌入式数据库**，不需要独立启动一个数据库服务，数据就在一个文件里。它的优势是零运维、单文件、备份就是拷贝，非常适合开发和单实例场景。限制也很明确：**写并发能力弱**，单写入者，多用户高并发时容易遇到锁的问题。

PostgreSQL 是独立的数据库服务，在并发控制、稳定性、扩展性和高级特性上更适合面向公网的多用户 Web 应用。课程先 SQLite 后 PostgreSQL，是因为**在开发和 MVP 阶段，SQLite 的零成本让你可以把精力放在业务逻辑上；等到部署上公网、面对真实并发时，再迁移到 PostgreSQL**。

### Q38：把 SQLite 换成 PostgreSQL，为什么接口可以不动？这次重构到底在证明什么？

因为模块 6.5 已经把**存储逻辑隔离在独立的边界后面**。`main.py` 里的路由和接口定义不变，改的是 `storage.py` 里面的实现。这是“**在不改变外部行为的前提下改变内部结构**”的验证：第一次是在本地把文件换成 SQLite，第二次是在线上把 SQLite 换成 PostgreSQL，**两次接口都没有破**。

用 ORM（比如 SQLAlchemy）时，切换数据库的主要动作往往只是**修改连接字符串**，业务代码不需要大面积改动。但这并不意味着可以随意写 SQLite 专属的原生 SQL——如果一开始就写了很多方言特定的语句，迁移时仍然需要处理数据类型和函数差异。

### Q39：从 SQLite 导数据到 PostgreSQL，实际执行的命令是什么？

**路径一：手动导出 SQL，修正语法差异后导入。** 先用 `sqlite3` 导出：

```bash
sqlite3 your_database.db .dump > sqlite_export.sql
```

然后把 SQLite 特有的语法（如 `AUTOINCREMENT`）和类型差异（如 datetime）手动调整为 PostgreSQL 兼容的写法，再导入：

```bash
psql -U 你的PG用户名 -d 你的PG数据库名 -f sqlite_export.sql
```

**路径二：用 `pgloader` 自动迁移。** 它能自动处理两边的语法差异：

```bash
pgloader sqlite:///path/to/your_database.db \
  postgresql://用户名:密码@主机:端口/数据库名
```

注意：`pg_dump` 是 **PostgreSQL 专属**的导出工具，不能直接读 SQLite 的 `.db` 文件，不要在迁移的第一步就用它。

### Q40：HTTP 是无状态的，“无状态”到底是什么意思？

**每个请求都是独立的，服务器不会自动记住上一个请求发生了什么**。你点一下、再点一下，服务器在协议层面把这两次点击当作两个互不相关的事件。购物车、登录状态这些需要“跨请求记忆”的东西，HTTP 本身不提供。

### Q41：cookie 和 session 是怎么配合“骗过”无状态的 HTTP 的？

服务器在响应中通过 `Set-Cookie` 把一个 **`session_id`（通常是 UUID）** 交给浏览器；浏览器之后的每次请求都自动把这个 cookie 带回同一个服务器；服务器用 `session_id` 去查找“这个访客之前是谁、做过什么”，从而把散落的请求**在应用层**认成同一个会话。

一句话分工：**cookie 负责运输身份标识，`session_id` 负责标识身份，HTTP 本身仍然是无状态的**。状态不是在协议层被“记住”的，是在应用层被“查出来”的。

### Q42：为什么 cookie 需要 `Secure` 和 `HttpOnly` 这类属性？

cookie 是浏览器自动携带的，如果被恶意脚本读取（XSS）或者在明文 HTTP 中传输，身份标识就会泄露。`Secure` 让 cookie 只在 HTTPS 连接中发送；`HttpOnly` 让 JS 无法读取它。这两个属性不是在“优化性能”，而是在**收窄身份标识可能暴露的通道**。


## 模块 7｜部署到公网：从“能跑”到“不死、不裸奔”

### Q43：最朴素的部署方案暴露了什么问题？

直接用 `python -m http.server` 或者在前台跑一个进程，能临时访问，但有三件事同时不成立：**进程随终端关闭而退出**（SSH 断开，网站就没了）；**服务器重启后不会自动恢复**；**应用端口直接暴露在公网上**，安全和域名的事情全部要你自己再包一层。

### Q44：systemd 解决的是什么问题？service 文件到底怎么写？

systemd 负责**进程常驻**。你写一个 service 文件，声明应用怎么启动、工作目录在哪里、崩了是否自动重启、开机是否自启。

创建 `/etc/systemd/system/myapp.service`：

```ini
[Unit]
Description=My FastAPI App
After=network.target

[Service]
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/main.py
Restart=always
RestartSec=5
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
```

几个字段的含义：`WorkingDirectory` 必须写对，否则应用里用相对路径读文件、写日志会找不到位置；`Restart=always` 让进程崩溃后自动拉起；`RestartSec=5` 是重启前的等待秒数；`PYTHONUNBUFFERED=1` 让日志实时进入 journal，否则 `journalctl` 里可能半天看不到输出。

写完之后：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
sudo systemctl status myapp
journalctl -u myapp -f
```

`daemon-reload` 不能省——你改了 service 文件但不 reload，systemd 用的还是旧配置。

### Q45：Nginx 的反向代理“反”在哪里？

正向代理是**替客户端出面**；反向代理是**替后端服务出面**。客户端只知道 Nginx 的地址，不知道真正的后端跑在哪个内部端口上。Nginx 收到 `/api` 的请求后，把它转发给内部的后端进程（比如 `127.0.0.1:8000`），后端**只监听本机，不直接暴露在公网**。

### Q46：Nginx 和 systemd 是什么关系？为什么两个都要？

它们是**两层不同的东西，配合使用**。

- **systemd** 管“**进程不要死**”：让后端程序作为服务常驻、自启、崩溃重启。
- **Nginx** 管“**请求怎么进来、怎么分**”：对外监听 80/443，静态文件自己发，`/api` 转发给后端。

正确的分工是：**应用只监听本机端口，对外由 Nginx 接管；进程由 systemd 托管**。少了 systemd，后端会死；少了 Nginx，后端要么裸奔在公网，要么静态文件也要经过应用进程，性能和安全性都更差。

### Q47：Nginx 怎么同时做静态文件和反向代理？给一个最小可用的 server 块。

放在 `/etc/nginx/sites-available/myapp`（然后软链到 `sites-enabled/`，或直接写在 `conf.d/` 下）：

```nginx
server {
    listen 80;
    server_name your-domain.com;

    # 前端静态文件
    root /var/www/myapp/frontend/dist;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # 后端 API 反向代理
    location /api {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

`try_files $uri $uri/ /index.html` 的作用：先找同名文件，再找同名目录，都找不到就回退到 `index.html`，这样 React Router 的前端路由在刷新子路径时才不会 404。`proxy_pass http://127.0.0.1:8000` 把 `/api` 开头的请求转给只监听本机的后端；`X-Forwarded-*` 头让后端知道原始客户端 IP 和协议。

改完配置后：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t` 先检查语法，通过了再 reload，避免把线上配置改崩。

### Q48：Nginx 在这一套部署里同时承担哪些角色？

至少三个：**静态文件服务器**（Vite 构建出来的产物由 Nginx 直接读盘返回，性能高于经过应用进程再输出）；**反向代理**（把 `/api` 动态请求转发给内部后端）；**TLS 终结**（HTTPS 的解密在 Nginx 这一层完成，内部后端可以用 HTTP 通信，降低证书和加解密负担）。

### Q49：域名解析和 HTTPS 在部署里各自解决什么？

**域名解析**解决“**人怎么找到你的服务器**”：DNS 把域名翻译成 IP，浏览器才能向正确的机器发请求。**HTTPS 解决“传输安全和服务器身份”**：证书用来加密通信的初始阶段并进行安全密钥交换，同时向客户端证明“你连到的确实是这个域名对应的服务器”。

### Q50：Let's Encrypt 和 certbot 在 HTTPS 里扮演什么角色？命令是什么？

Let's Encrypt 是一个**证书颁发机构（CA）**，certbot 是向它申请证书并部署到 Web 服务器的客户端。certbot 通过在 Web 服务器的指定路径下放置一个临时文件，让 Let's Encrypt 的验证服务器通过 HTTP 请求确认“你确实控制着这个域名”，验证通过后 CA 签发证书。证书有有效期，所以还需要定期续期。

以 Nginx 为例，安装 certbot 后常用命令：

```bash
sudo certbot --nginx -d your-domain.com
```

它会自动完成域名验证、申请证书并修改 Nginx 配置启用 HTTPS。续期测试可以用：

```bash
sudo certbot renew --dry-run
```


## 把命令按“发生顺序”串起来

**本地 → GitHub**：`ssh-keygen` → 公钥加到 GitHub → `git init` / `add` / `commit` → `git remote add origin` → `git push -u origin main`。

**本地 → 服务器**：`ssh-copy-id` 把本地公钥放到服务器 → `ssh root@IP` 登录。

**服务器 → GitHub**：服务器上 `ssh-keygen` → 服务器公钥加到 GitHub → `git clone` 拉代码 → 之后 `git pull` 更新。

**服务器上跑起来**：写 `.service` 文件 → `daemon-reload` → `enable --now` → Nginx 配 `root` 和 `proxy_pass` → `nginx -t` → `reload nginx`。

**HTTPS**：`certbot --nginx -d 域名` → 自动改 Nginx 配置 → `certbot renew --dry-run` 验证续期。

**换数据库**：`sqlite3 .dump` 导出（或 `pgloader`）→ 导入 PostgreSQL → 改 `storage.py` 里的连接串 → 接口不动。


## 整条链路的最短记忆版（按模块顺序）

**模块 2**：浏览器 → DNS → IP + 端口 → 服务器；`ssh-keygen` 生钥匙 → `ssh-copy-id` 放公钥 → `ssh root@IP` 进门。

**模块 3**：HTML 结构 / CSS 样式 / JS 行为 → `git init` / `add` / `commit` / `remote add origin` / `push -u` 存档 → 服务器 `git clone` / `git pull` → Nginx 静态文件上线。

**模块 4**：Node.js 是运行时底座 → npm 管依赖 → Vite 负责构建和热更新 → React 把界面变成状态的函数 → Next.js 在构建之上提供路由和 SSR。

**模块 5**：API 是前后端约定 → 手搓 HTTP 看清请求/响应/状态码 → FastAPI 接管重复劳动 → CORS 是后端对浏览器安全模型的明确回应。

**模块 6**：文件撑不住 → SQLite 记住数据 → 重构把存储隔离到边界后面 → HTTP 无状态 → cookie 运 `session_id` → 应用层“认出同一个人” → `sqlite3 .dump` 或 `pgloader` 迁到 PostgreSQL。

**模块 7**：systemd 的 `WorkingDirectory` + `Restart=always` 让进程不死 → Nginx 的 `try_files` 管静态、`proxy_pass` 管 API、TLS 终结解 HTTPS → DNS 让人找到你 → `certbot --nginx` 给 HTTPS 发证书 → 数据库迁移，接口不破。

每一个工具出现的位置，都是因为它前面那个环节**单独撑不住了**。
