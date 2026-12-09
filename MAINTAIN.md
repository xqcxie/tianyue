# 天悦工程软件发布站 · 维护手册
> 南京天悦电子科技有限公司　最后一次更新：2026-12-09
>
> 这份手册把整套发布站的构成、账号、链接、更新步骤和踩过的坑都记下来。以后换人维护、或者隔几个月再来改，只看这一页就能接着干，不需要翻历史对话。
---
## 1. 这套东西由什么组成
| 角色 | 放在哪 | 地址 |
| --- | --- | --- |
| 下载页面（客户看到的网页） | GitHub Pages，仓库 `xqcxie/tianyue` | <https://xqcxie.github.io/tianyue /> |
| 安装包 + 芯片手册 PDF | Gitee 发行版（Releases 附件） | <https://gitee.com/hearingaid/tianyue/releases> |
| 页面源文件 | 本地 + GitHub 仓库根目录 | `C:\Users\xieqing\Desktop\工作项目\天悦工程软件`（数据 + `index.html`）／仓库根目录（`index.html`、`README.md`、`logo-mark.png`） |
一句话：**网页在 GitHub，文件在 Gitee，页面里用直链指向 Gitee 的附件。GitHub 上不存任何安装包。**
这么分工的原因：GitHub Pages 免费、稳定、支持自定义首页且国内多数网络可访问；Gitee 在国内下载速度快、发行版附件单文件可到 100 MB 且不占仓库配额。两者都不需要备案域名。
---
## 2. 账号与入口
| 平台 | 账号 | 用途 | 控制台 |
| --- | --- | --- | --- |
| GitHub | `xqcxie`（邮箱 183495317@qq.com） | 托管页面 | <https://github.com/xqcxie/tianyue> |
| Gitee | `hearingaid`（谢青） | 托管安装包与 PDF | <https://gitee.com/hearingaid/tianyue> |
两个仓库均为**公开**，客户不需要账号即可下载。
**令牌（token）**：命令行上传需要令牌，不要写进任何文件或聊天里，用环境变量或临时文本保存，用完即删。
- GitHub：classic PAT，勾选 `repo` 权限，<https://github.com/settings/tokens>（有效期最长建议 30 天，到期重建）
- Gitee：私人令牌，勾选 `projects` + `releases`，<https://gitee.com/profile/personal_access_tokens>
---
## 3. 当前在架清单
### 3.1 芯片手册（4 份，同一 release，**页面排在最前**）
tag：`datasheets-v1`
| 芯片 | 附件名 | 大小 |
| --- | --- | --- |
| HA601SC | `HA601SC_Datasheet-v1.2.pdf` | 1.42 MB |
| HA631SC | `HA631SC_Datasheet.pdf` | 1.85 MB |
| HA702LC | `HA702LC_Datasheet-V1.1.pdf` | 1.46 MB |
| HA3950 | `HA3950_Datasheet.pdf` | 0.73 MB |
文件名必须保持英文/数字。**中文文件名会变成一长串 %E4%B8%AD 形式的乱码直链**，客户看着像钓鱼链接。
### 3.2 软件（5 个版本，并列，不分新旧）
| 软件 | 版本 | Gitee tag | 附件名 | 大小 | 发布日 |
| --- | --- | --- | --- | --- | --- |
| 天悦B系统工程软件（HA601SC / HA631SC）· 新固件专用 | v0.9.3.7 | `ty-bsystem-0.9.3.7` | `setup.zip` | 65.3 MB | 2026-08-12 |
| 天悦B系统工程软件（HA601SC / HA631SC）· 旧固件专业版 | v0.9.1.3 | `ty-bsystem-0.9.1.3` | `setup.zip` | 63.9 MB | 2025-02-26 |
| 天悦B系统工程软件 · 客户版（HA601SC / HA631SC） | v1.0.0.4 | `ty-bsystem-client-1.0.0.4` | `setup.zip` | 63.9 MB | 2023-11-02 |
| HA702 工程软件（HA702LC） | v0.0.7.8 | `ha702-0.0.7.8` | `setup.zip` | 82.3 MB | 2026-07-15 |
| HA3950 工程软件（HA3950） | v0.0.4.4 | `ha3950-0.0.4.4` | `setup.zip` | 21.7 MB | 2026-06-11 |
直链规则固定为：
```
https://gitee.com/hearingaid/tianyue/releases/download/{tag}/setup.zip
```
下载时浏览器直接就下，不跳转、不注册、无需登录。
---
## 4. 三种日常维护操作
### 4.1 新增一个软件版本（最常用）
1. 打包 zip。文件名建议用 ASCII（如 `ty-bsystem-0.9.3.9.zip`），不要空格。
2. 在 Gitee 仓库 → 发行版 → 新建发行版。tag 按现有规则拼：`ty-bsystem-{版本}`、`ty-bsystem-client-{版本}`、`ha702-{版本}`、`ha3950-{版本}`，版本号带点、不带 v。
3. 上传附件，附件名统一填 `setup.zip`（这样直链规则不变；解压出来的目录名不同，客户仍能区分）。
4. 复制附件直链，浏览器测一下能不能下（应该直接弹下载、返回 200）。
5. 改页面 `index.html`：复制一张现有的 `<article class="pcard">`，改 chip 标签、`<h3>` 标题、`<div class="ver-line">` 版本号、`<p class="desc">` 描述、`<div class="scene">` 适用行、`<dl class="meta">` 里的大小与发布日，以及 `<a class="btn" href>` 的直链。新卡片插在对应上位机板块的末尾——**不能插到芯片手册板块前面**，页面顺序固定为「手册 → 上位机 → 版本对照」。
6. 改 hero 统计（顶部四个数字）：数据手册份数、上位机版本数、安装包总大小、页面更新日。
7. 把 `index.html` 传回 GitHub（见 4.4）。Pages 自动构建，约 1–3 分钟。
8. 浏览器 Ctrl+F5 或加 `?v=时间戳` 验证，确认新卡片和下载按钮都在。
### 4.2 同一个版本重发（内容改了但版本号不变）
Gitee 发行版 → 编辑该 release → 删掉旧附件 → 上传新的 `setup.zip`（同名即可）。
- 直链不变，页面一行都不用改。
- Gitee 有 CDN 缓存，重发后短时间内可能仍下到旧包，急的话让客户在链接后加 `?t=时间戳`，或者干脆把版本号往上提一位、走 4.1 的流程。
### 4.3 新增或替换芯片手册
- 替换现有某份：进 `datasheets-v1` release，删旧附件、传同名新文件，直链不变。
- 新增一份：继续往 `datasheets-v1` 里加；如果手册整体换代（如全系列升版），新建 `datasheets-v2`，页面表格的 4 条链接一起换。
- 页面表格每行结构是固定的四列（型号 / 文档 / 大小 / 下载），照抄一行改内容即可；新增型号时记得同步 hero 的「数据手册」计数。
### 4.4 改页面并上线
**办法 A（推荐，最稳）：网页直接改**
打开 <https://github.com/xqcxie/tianyue> → 点 `index.html` → 右上铅笔图标 → 改完 → 底部 Commit changes。
不需要令牌、不需要命令行，也不会受国内 git 网络影响。适合改文案、改链接、加减卡片。
**办法 B：命令行 API 上传（批量改或想留本地副本时用）**
`git push` 在本地实测会超时（两次 300 秒失败），不要再用，直接走 Contents API：
```powershell
# 1) 取当前文件 sha（更新已有文件必须带 sha）
$h = @{ Authorization='token <PAT>'; 'User-Agent'='ty'; Accept='application/vnd.github+json' }
$meta = Invoke-RestMethod -Uri 'https://api.github.com/repos/xqcxie/tianyue/contents/index.html' -Headers $h
# 2) 组装 body（JSON 文件必须是 UTF-8 无 BOM，见下方“坑”）
$b64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes('index.html'))
$j = @{ message='update page'; content=$b64; sha=$meta.sha; branch='main' } | ConvertTo-Json -Compress
$enc = New-Object System.Text.UTF8Encoding($false)
[IO.File]::WriteAllText('body.json', $j, $enc)
# 3) PUT
curl.exe -s -X PUT -H "Authorization: token <PAT>" -H "Content-Type: application/json" `
  --data-binary "@body.json" `
  "https://api.github.com/repos/xqcxie/tianyue/contents/index.html"
```
新增文件（如换 logo 图）时不要传 `sha`，直接 PUT 到 `contents/{文件名}`。
---
## 5. 坑位清单（都实际踩过）
1. **JSON 带 BOM 会 400**：报 `Problems parsing JSON`。PowerShell 的 `[IO.File]::WriteAllText` 默认写带 BOM 的 UTF-8，必须用 `UTF8Encoding($false)`。
2. **git push 超时**：本地 300 秒拿不下，改用网页编辑或 Contents API。
3. **Pages 有 CDN 缓存**：改完立刻刷可能还是旧页面，加 `?v=N` 或 Ctrl+F5；构建状态可查 `https://api.github.com/repos/xqcxie/tianyue/pages/builds/latest`。
4. **Gitee 网页拖拽上传经常失败**：在浏览器里点上传没反应时，改用 OpenAPI（`POST /repos/{owner}/{repo}/releases/{id}/attach_files`）+ `curl.exe -F` 上传，稳定。
5. **Gitee release 的 `body` 不能留空**，否则 API 返回 400。
6. **附件同名**：5 个包都叫 `setup.zip`，客户下多个会重名。若要区分，可改成 `ty-bsystem-0.9.3.7.zip` 这类带版本号的名字，但页面直链要同步改。
7. **配额**：Gitee 社区版单仓库 500 MB、仓库内单文件 50 MB（网页上传限 10 MB，API/客户端可到 100 MB），**发行版附件单文件 100 MB、单仓库附件合计 1 GB，且不占仓库 500 MB 配额**。当前 297 MB，还很宽裕。
8. **别去试的路**：Gitee Pages 已于 2024-05 下线不会恢复；腾讯云 CloudBase / EdgeOne Pages 免费额度受限或大陆需备案；Cloudflare Pages 国内时通时不通；阿里云 OSS / 腾讯云 COS 默认域名对 HTML 强制下载，且正式使用要备案域名。
---
## 6. 页面结构（改版时的地图）
`index.html` 单文件，无外部依赖（logo 是同目录的 `logo-mark.png`）。
**内容顺序固定：芯片手册在最前，上位机在后。** 客户第一眼要找的是手册，不是安装包。
| 顺序 | 区块 | 说明 |
| --- | --- | --- |
| 1 | 页头 `.brand` | 公司 logo 图形 + 「天悦电子 / TIANYUEE ELECTRONIC」 |
| 2 | 导航 | 芯片手册、601/631 系列、702/3950 系列、版本对照（顺序与正文一致） |
| 3 | hero | 页面标题 + 四个统计数字（手册份数 / 上位机版本数 / 总量 / 更新日） |
| 4 | `#datasheets` | **芯片手册表格，4 行，排在所有上位机之前** |
| 5 | `#b-series` | 天悦 B 系统上位机，3 张 `.pcard`，标题注明 HA601SC / HA631SC |
| 6 | `#ha-series` | HA 系列上位机，2 张 `.pcard`（HA702LC、HA3950） |
| 7 | 版本对照 | B 系统三版对照表 |
| 8 | 使用提示 | 3 条注意事项：先看手册、解压即用、按固件选版本 |
| 9 | 页脚 | 仅公司全称 + 版权行（无外链、无渠道说明，客户要求删掉过） |
设计基调：深色底、蓝紫渐变强调色、卡片式排布，移动端单列自适应。
---
## 7. 变更台账
| 日期 | 动作 |
| --- | --- |
| 2026-12-09 | 站点搭建完成：GitHub Pages 上线，5 个软件包 + 4 份手册上传到 Gitee 发行版 |
| 2026-12-09 | 页面改为 5 版本并列（取消新旧版分区）、标注芯片型号、导航改名 601/631 与 702/3950、删除 Gitee 镜像入口与底部渠道说明 |
| 2026-12-09 | B 系统文案统一为「同时支持 HA601SC / HA631SC」 |
| 2026-12-09 | 新增芯片手册板块 |
| 2026-12-09 | 页头换成公司正式 logo（裁出透明底图形 + 白字重写公司名） |
| 2026-12-09 | 板块顺序调整：芯片数据手册提到最前，上位机整体后移；导航、标题、hero 统计与使用提示同步改口径 |
以后每次改动，在这里补一行。
---
## 8. 出问题了怎么查
- **页面打不开**：先看 <https://github.com/xqcxie/tianyue> 仓库是否正常、`index.html` 是否在根目录；再看 Pages 设置里 Source 是不是 `main` 分支 `/ (root)`；最后查 builds 状态有没有失败。
- **点下载没反应 / 下到旧包**：直接浏览器打开那条 Gitee 直链测；打不开说明 release 被删或附件被换，去 releases 页核对 tag 与附件名。
- **页面样式错乱**：多半是改卡片时少闭合了标签，用网页编辑对照相邻卡片逐行比对。
- **国内访问慢**：页面本身很小（约 24 KB），慢通常是 GitHub Pages 线路问题，让客户刷新或换网络；安装包走 Gitee，一般很快。
