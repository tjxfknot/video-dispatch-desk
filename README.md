# 视频发布台（Video Dispatch Desk）

一款运行在本地的跨平台短视频多账号发布桌面应用（基于 Electron + Playwright），专注于**抖音、微信视频号、小红书**三个平台的本地化批量编排、专属浏览器多账号隔离、一次总览确认自动发布与官方回执核查。

所有账号登录态、草稿与发布记录均保存在用户本机，**不上传第三方服务器、不导出 Cookie、不依赖大模型 API 或外挂脚本**。

---

## v0.6.14 更新

v0.6.13 的 Windows 测试未通过，未生成安装包。本版恢复了旧版封面算法对照测试的图像缩放设置，并让小红书的模拟空白页测试使用正常的入口等待时间。保留全部校验要求。

- **视频号封面**　等编辑器显示所选图片、确认按钮可用后再保存，回到表单再核对一次。预览仍是视频首帧或图片不符时会停在提交前。
- **登录与上传**　区分回到扫码页、主页加载超时和上传无进展。视频号能识别文字形式的上传百分比。显示 100% 后仍需核对完成信号。专属浏览器流程的视频上限为 2 GiB，单张封面为 20 MiB，平台自身的限制仍适用。
- **发布记录**　平台回执确认定时后，显示「平台已预约」和北京时间，可按结果筛选。预约只代表平台已接受排期，到点后请在作品管理中确认是否公开。遇到「结果待核查」请先查原作品，避免重复提交。
- **抖音和小红书**　抖音能核对透明封面并复查封面编辑后的文案。小红书省去可选控件缺失时的等待，指定可见范围仍须核对一致。

## 视频号遇到问题时

| 页面提示 | 建议操作 |
| --- | --- |
| 退回登录页 | 在该账号的专属窗口重新扫码。切换账号后，先核对当前身份。各账号的本地目录独立，登录有效期由平台决定。 |
| 主页加载超时 | 先检查网络及代理连接。待主页显示后再核对账号，无需解绑。 |
| 上传停滞或封面不一致 | 检查原页面的进度、转码结果和封面预览。程序不会自行重传或重发。 |
| 审核未通过 | 在平台作品管理查看审核原因。已有作品编号仍可能未通过审核。 |

## 支持平台与能力矩阵

| 平台 | 专属浏览器账号隔离 | 封面设置 | 文案与话题 | 自主/内容声明 | 定时发布（北京时间） | 官方作品接口回执核查 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **抖音** | 支持 | 横 + 竖双封面 / 视频默认 | 原生话题回读 | 已核对 5 项原文 | 2 小时后 ～ 14 天内 | 支持（含可见范围/审核状态） |
| **微信视频号** | 支持 | 横、竖封面 / 视频默认 | 标题进描述 + 话题 | 已核对 5 项原文 | 5 分钟后 ～ 30 天内 | 支持（含原创拦截弹窗处理） |
| **小红书** | 支持 | 竖版封面 / 视频默认 | 话题候选精确匹配 | 已核对 3 项原文 | 1 小时后 ～ 14 天内 | 支持（自动等待入库刷新） |

### 核心设计原则
- **多账号专属浏览器隔离**：每个创作者的每个平台账号独立分配一个本机 Chromium 用户目录（自动调用系统已安装的 Google Chrome 或 Microsoft Edge），绝不读取日常浏览器的 Cookie 或历史记录，发布前重新核对账号。
- **发布前严格核验与防重发**：每次提交前强制重新校验当前窗口登录身份、本地素材文件指纹与页面回读结果；任一必填项、封面像素、定时时间或账号身份不匹配即刻中止，绝不猜测或自动重发。
- **单次点击保护与官方回执**：提交动作采用持久化单次许可协议，提交后只读查询平台作品管理接口获取唯一作品编号与链接；若暂时无法确认，明确标记为「结果待核查」而非冒充成功。
- **支持本地演练**：可在不登录、不上传的前提下完成任务校验与本地演练，导出脱敏 JSON 报告。

---

## 系统支持与验证说明

- macOS 支持 Apple Silicon 机型，Windows 提供 64 位便携包。
- 本版使用合成页面和测试素材做离线回归，没有在真实账号上重新发布视频。平台界面或账号权限变化仍可能影响发布。首次使用请先做本地演练，再核对平台、账号、可见范围和时间。
- 安装包未做商业代码签名或 Apple 公证。请从本仓库发布页下载，核对同页 SHA256SUMS.txt 中的文件校验值。如遇系统警告，请先确认来源与完整性。

---

## 下载与运行（普通用户）

前往本仓库的 **[Releases](https://github.com/tjxfknot/video-dispatch-desk/releases)** 页面下载对应系统的免安装压缩包。运行前请确保电脑已安装 **Google Chrome** 或 **Microsoft Edge**（Windows 10/11 通常已自带 Edge）。

### macOS（Apple Silicon M 系列芯片）
1. 下载 `video-dispatch-desk-<版本>-mac-arm64.zip` 并解压，将 `视频发布台.app` 拖入「应用程序」文件夹。
2. 打开应用前请退出旧版，等待原任务结束。升级时保留本机数据目录。

### Windows（64 位）
1. 下载 `video-dispatch-desk-<版本>-win-x64.zip`，完整解压到任意非临时目录（例如 `D:\Tools\video-dispatch-desk\`）。
2. 双击目录中的 `视频发布台.exe` 启动。

### 基本使用流程
1. **添加创作者与账号**：进入「账号与模板」→ 新建创作者、勾选默认平台并保存。
2. **专属窗口登录绑定**：在对应平台账号卡片点击用 Chrome / Edge 打开官方窗口，在官方页面完成扫码登录，回到工作台确认绑定账号标识。
3. **创建任务与发布**：进入「新建发布」→ 选择创作者、本地视频、封面、文案、话题、声明与发布时间 → 点击「发布到所选平台」进入总览核对 → 确认后程序自动完成上传、填写、提交与回执核查。

---

## 源码运行、测试与二次开发（开发者）

### 环境要求
- Node.js 20+（推荐 Node.js 22 LTS）
- npm 10+
- 本机已安装 Google Chrome 或 Microsoft Edge（用于运行含本地合成网页的 Playwright 离线测试与实际桌面运行）

### 常用命令
```bash
# 1. 克隆仓库并安装依赖
git clone https://github.com/tjxfknot/video-dispatch-desk.git
cd video-dispatch-desk
npm ci

# 2. 运行全量离线自动化测试（外部网络请求全部被拦截，仅本地合成页面验证）
npm test

# 3. 本地开发模式启动桌面应用
npm start

# 4. 打包免安装压缩包
npm run dist:mac    # 在 macOS 上产出 dist/video-dispatch-desk-*-mac-arm64.zip
npm run dist:win    # 在 Windows 上产出 dist/video-dispatch-desk-*-win-x64.zip
```

### 目录结构速览（方便二次修改）
```text
app/
├── main.cjs                          # Electron 主进程：窗口管理、IPC、本地数据与协议处理
├── preload.cjs                       # 安全预加载桥（contextIsolation + sandbox）
├── assets/                           # 应用图标（icns / ico / png）
├── core/                             # 核心业务逻辑（与 Electron 解耦，可独立 Node 测试）
│   ├── domain.cjs                    # 平台定义、草稿归一化、任务校验、报告导出
│   ├── accounts.cjs                  # 创作者、账号、专属浏览器环境数据模型
│   ├── store.cjs                     # 原子持久化 JSON 存储（含 Windows 防文件锁重试）
│   ├── connection-vault.cjs          # 系统级安全存储加密封装
│   ├── browser-platforms.cjs         # 三平台域名白名单与首页身份解析规则
│   ├── browser-self-identity.cjs     # 页面内被动观测官方用户信息接口（小红书等）
│   ├── browser-driver.cjs            # Chromium 专属配置目录启动与页面驱动
│   ├── managed-browser.cjs           # 多账号浏览器生命周期与登录态复查
│   ├── managed-publish-job.cjs       # 任务快照构建、素材指纹与单次提交约束
│   ├── managed-publisher.cjs         # 任务状态机、并发锁与防重发保护
│   ├── managed-receipt.cjs           # 平台作品链接与编号格式校验
│   ├── douyin-publish-driver.cjs     # 抖音原生控件驱动（上传/双封面/话题/定时/回执）
│   ├── native-publish-driver.cjs     # 视频号与小红书原生控件驱动
│   ├── douyin-work-list.cjs          # 抖音作品列表官方接口被动观测与匹配
│   ├── tencent-post-list.cjs         # 视频号作品列表官方接口被动观测与匹配
│   ├── xiaohongshu-note-list.cjs     # 小红书笔记列表官方接口被动观测与匹配
│   ├── publish-schedule.cjs          # 各平台北京时间定时窗口与边界校验
│   ├── publish-settings.cjs          # 共同声明、平台声明映射与定位规则
│   └── publish-location-driver.cjs   # 平台定位控件清理与设置驱动
└── renderer/                         # 桌面端界面（原生 HTML/CSS/JS，无前端构建步骤）
    ├── index.html
    ├── styles.css
    ├── app.js
    └── *-ui.js / publish-*.js
tests/                                # 基于 node:test 的全量离线测试与合成夹具
.github/workflows/                    # CI 离线测试（Mac + Win）与 Tag 自动发版工作流
```

### 二次修改常见入口
- **适配平台网页改版**：
  - 抖音表单与回执逻辑在 `app/core/douyin-publish-driver.cjs` 与 `app/core/douyin-work-list.cjs`；
  - 视频号与小红书控件逻辑在 `app/core/native-publish-driver.cjs`、`app/core/tencent-post-list.cjs`、`app/core/xiaohongshu-note-list.cjs`；
  - 修改选择器后请务必补充或运行 `npm test` 验证离线合成页面回归。
- **调整平台声明文案或定时范围**：分别修改 `app/core/publish-settings.cjs` 与 `app/core/publish-schedule.cjs`。
- **隔离调试数据目录**：启动时传入 `--test-data-dir <目录路径>` 即可使用独立数据目录，不影响正常本地库：
  ```bash
  npx electron . --test-data-dir /tmp/vdd-dev-data
  ```

---

## 本机数据存储位置

应用的所有本地数据默认存放在系统应用数据目录下的 `分发台` 文件夹：
- **macOS**：`~/Library/Application Support/分发台/`
- **Windows**：`%APPDATA%\分发台\`

包含：
- `library.json`：创作者、账号备注、模板、草稿与发布记录
- `browser-profiles/<env-uuid>/`：各账号独立的浏览器用户数据目录（登录态保留在浏览器自身目录内）
- `live-diagnostics/`：本地诊断文件，可能包括页面截图、账号信息、文案和作品链接。提交问题反馈前请先脱敏，勿上传整个数据目录。

---

## 免责声明与开源协议

- 本项目仅供创作者个人合规管理自有账号与本地视频发布效率提升使用。使用过程中请严格遵守抖音、微信视频号、小红书等各平台的官方服务条款与内容规范；任何账号操作均需由使用者本人登录并明确确认。
- 本项目采用 **[MIT License](./LICENSE)** 开源协议，作者：`tjxf`。
