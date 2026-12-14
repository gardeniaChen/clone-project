# clone-project
根据业务需求克隆的存储库
# 🌟 我的精选开源资源库 (My Awesome Repos)

> 这是一个专门用于收集、分类和存储优秀开源项目链接的仓库。持续更新中...

## 📖 目录
[个人项目](#个人项目)
- [🧠 自动滚动与智能翻页](#-自动滚动与智能翻页)
##
[clone项目](#clone项目)
  
- [🔄 Gitee 与 GitHub 协同工具](#-gitee-与-github-协同工具)
- [🏗️ 优秀项目模板与架构](#️-优秀项目模板与架构)
- [🛠️ 实用开发工具](#️-实用开发工具)
- [侧边栏标题段落互链](#侧边栏标题段落互链)
- [Bot 机器人](#bot-机器人)
- [个人服务器选择配置](#个人服务器选择配置)
- [ai prompt使用模板与人机协作架构](#ai-Prompt使用模板与人机协作架构)


---
## 侧边栏标题段落互链
GitHub Wiki 侧边栏（原生方案，所有访客可见）

--- 

· GitHub 官方 doc 文档
https://docs.github.com/zh/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#section-links

· GitHub 官方 Wiki 侧边栏说明：
    https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki
· GitHub Wiki 

·页面编辑总览：
    https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages

独立文档站 + 侧边栏（托管到 GitHub Pages，所有访客可见）

· Docsify（最轻量，loadSidebar: true 自动侧边栏）：
    https://github.com/docsifyjs/docsify
    
官网：https://docsify.js.org
· Rspress（自动导航/侧边栏，配置清晰）：
   https://github.com/web-infra-dev/rspress
    
官网：https://rspress.dev
· VitePress（Vue 官方推荐，替代 VuePress）：
    https://github.com/vuejs/vitepress
    
官网：https://vitepress.dev
· GitHub Pages 官方文档：
 https://docs.github.com/en/pages

纯 README 锚点跳转（无侧边栏，但所有访客可跳转）
    
*

## bot 机器人
**[⬆️ 返回目录](#-目录)
*
https://github.com/unmev/douyin-auto-fire*

*
另一个活跃分支（halfwaystudent 版，支持多账号与 Web 控制台）：https://github.com/halfwaystudent/douyin-sparkflow
*


## 🧠 自动滚动与智能翻页
*与阅读器、沉浸式网页、轮播图、分页器相关的优秀开源项目。*
[⬆️ 返回目录](#-目录)

* [fullPage.js](https://github.com/alvarotrigo/fullPage.js) - 一个非常强大的全屏滚动（整页翻页）库，支持鼠标滚动翻页。
* [Swiper](https://github.com/nolimits4web/swiper) - 现代移动端和 PC 端最强大的触摸滑动/翻页插件。
* [Splide](https://github.com/Splidejs/splide) - 轻量级、无依赖的滑块/翻页轮播图库，非常流畅。
* [Epub.js](https://github.com/futurepress/epub.js) - 强大的电子书渲染引擎，常用于网页端智能阅读器（含翻页逻辑）。

## 🔄 Gitee 与 GitHub 协同工具
[⬆️ 返回目录](#-目录)
*用于两个平台之间的代码镜像、同步与协同管理。*

* [Gitee 官方镜像功能](https://gitee.com/) - Gitee 原生自带的 Push/Pull 镜像功能，无需代码即可自动同步到 GitHub。
* [mmclouds/gitee-sync](https://github.com/mmclouds/gitee-sync) - 专用于 Gitee -> GitHub 单向同步的 GitHub Action。
* [NEVSTOP-LAB/GitHub-Gitee-Sync](https://github.com/NEVSTOP-LAB/GitHub-Gitee-Sync) - 功能全面的双向同步工具，支持 Releases、Wiki 等附属信息。
* [GitSync-Bridge](https://github.com/lionel1021/GitSync-Bridge) - 为中国开发者网络环境优化的双向同步方案，宣称无需 VPN。

## 🏗️ 优秀项目模板与架构
*适合新项目起步的模板，包含 Monorepo 结构和 CI/CD 配置。*
[⬆️ 返回目录](#-目录)

* [hamlim/vndr](https://github.com/hamlim/vndr) - 结构非常清晰的标准 Monorepo 模板，适合初学者从单项目过渡到多项目。
* [usings/monorepo-starter](https://github.com/usings/monorepo-starter) - 主打零配置和一致性的 Monorepo 模板，预置了 Linting、Commit 规范等。
* [next-nest-turbo-boilerplate](https://github.com/xxx/next-nest-turbo-boilerplate) - (示例) 经典的全栈组合：Next.js + NestJS + Turborepo 管理。

## 🛠️ 实用开发工具
*提升开发效率的工具、插件和命令行应用。*
[⬆️ 返回目录](#-目录)

* [GitHub Copilot](https://github.com/features/copilot) - AI 结对编程工具，自动补全代码。
* [Prettier](https://github.com/prettier/prettier) - 代码格式化工具，强制统一代码风格。
* [draw.io](https://github.com/jgraph/drawio) - 免费强大的在线流程图、架构图绘制工具（支持存放到 GitHub）。

## 个人服务器选择配置
--
本项目在架构设计上参考了以下 GitHub 开源项目。建议优先查看与“Cloudflare Workers + D1/KV + 百度网盘”组合重合度较高的项目。
<details><summary><b></b> (点击展开)</summary>
有的，而且你的思路和社区里一些已经很成熟的开源项目方向高度一致。GitHub上确实有不少项目在解决你设想的“Cloudflare Workers + 百度网盘 + D1/KV”这套组合拳中的不同环节，可以直接参考甚至复用。

🎯 优先参考：与你的架构高度重合

1. PicMan：几乎是你设想的“原型机”
这个项目的架构逻辑和你计划书里的几乎一模一样。它把百度网盘当私人图床，后端跑在 Cloudflare Workers 上，元数据存在 D1，令牌存在 Durable Objects，缩略图缓存在 KV，明确写着“不用买服务器、不用备案”。它处理了百度 OAuth 授权、Token 刷新、文件分片上传等关键细节，甚至考虑了 Workers 免费版的 CPU 限制。直接读它的源码，能帮你把“Worker ↔ 百度 API”这条最核心的链路彻底跑通。

2. CList：你架构的“增强版”参考
同样基于 Cloudflare Workers + D1，但它提供了更完整的网页 UI、WebDAV 端点、文件预览、分享和审计日志功能。它明确支持百度网盘后端，并处理了基于 Refresh Token 的访问。如果你未来想让系统支持 WebDAV 挂载（方便多设备同步文件），这是一个极佳的起点。

3. OpenList-Worker：解决“存储聚合”的终极方案
如果你不只满足于百度网盘，未来想挂载多个存储源，这个项目是标杆。它是知名项目 OpenList 的 TypeScript + Serverless 移植版，专为 Cloudflare Workers 等边缘平台重写，内置81个存储驱动，开箱即用地挂载各类网盘。可以参考它如何用模块化的方式管理多种存储后端，为你未来的扩展留好接口。

📦 其他值得关注的项目

全栈脚手架参考：moments-workers 是一个基于 Workers + Hono + React + D1 + KV 的完整全栈项目，包含了用户注册登录、权限管理、文件上传等全套逻辑，可以直接作为你业务逻辑层的骨架来学习。

百度网盘 API 封装：如果你不想从零处理百度 API 的细节，社区有百度网盘 MCP Server等封装项目，涵盖了用户信息、文件上传下载、搜索等核心接口，可以作为你 Worker 调用百度 API 时的参考实现。

💡 如何利用这些项目

你的项目不需要从零开始“造轮子”。最聪明的做法是“拼装”：

· 认证与文件链路：参照 PicMan 的 Worker 代码，搞定百度 OAuth 和文件上传下载。
· 数据库与界面：借鉴 CList 的 D1 表结构设计和 Web UI 逻辑。
· 未来扩展：研究 OpenList-Worker 的存储驱动架构，为接入更多存储源留好接口。

你之前担心的 Obsidian 同步场景，社区里也有现成的插件（如 obsidian-baidu-netdisk-sync）实现了基于百度网盘的加密同步，验证了这条路在个人工具场景下的可行性。
</details>

### 核心参考项目

| 项目 | 说明 | 链接 |
|---|---|---|
| **CList** | 与本项目架构最接近的完整实现，基于 Cloudflare Workers + D1，支持百度网盘等多种存储后端，并提供 WebDAV 端点。 | [ooyyh/Cloudflare-Clist](https://github.com/ooyyh/Cloudflare-Clist) |
| **OpenList-Worker** | OpenList 的 TypeScript + Serverless 移植版，内置 81 个存储驱动，适合研究“多存储聚合”架构。 | [OpenListTeam/OpenList-Worker](https://github.com/OpenListTeam/OpenList-Worker) |
| **moments-workers** | 基于 Workers + Hono + React + D1 + KV 的全栈项目，包含用户注册登录、文件上传、权限管理等逻辑，可作为业务骨架参考。 | [chengzhnag/moments-workers](https://github.com/chengzhnag/moments-workers) |
| **百度网盘 MCP Server** | 百度网盘官方 MCP Server，涵盖用户信息、文件上传下载、搜索、管理等核心 API，适合作为 Worker 对接百度 API 的参考实现。 | [baidu-netdisk/mcp](https://github.com/baidu-netdisk/mcp) |

### 其他相关项目
<details>
  <summary><b>点击展开</b></summary>
  
| 项目 | 说明 | 链接 |
|---|---|---|
| **Obsidian 百度网盘同步插件（minLaoGe）** | 高可靠双向同步，支持事务原子性、3-Way 冲突保护和端到端加密。 | [minLaoGe/obsidian-baidu-netdisk-sync](https://github.com/minLaoGe/obsidian-baidu-netdisk-sync) |
| **Obsidian 百度网盘同步插件（owl234）** | Obsidian 社区插件列表收录的同步插件。 | [owl234/obsidian-baidu-netdisk-sync](https://github.com/owl234/obsidian-baidu-netdisk-sync) |
| **PanClone** | 百度网盘第三方客户端实现，可作为文件上传、下载、复制、移动、分享等操作的补充参考。 | [dormantxxy/PanClone](https://github.com/dormantxxy/PanClone) |
| **PicMan（介绍文章）** | 百度网盘 + Cloudflare Workers 的图床/文件管理器，验证了“Worker ↔ 百度 API”核心链路。未直接检索到 GitHub 仓库，可在 `locdd.com` 搜索 “PicMan 百度网盘 Cloudflare Workers” 查阅。 | 介绍文章搜索关键词：`PicMan 百度网盘 Cloudflare Workers` |
  
## 使用建议
- 优先参考 **CList** 和 **OpenList-Worker**，它们与本项目“Worker 做公网入口、D1 管元数据、百度网盘管文件”的分层设计重合度最高。
- 对接百度 OAuth 与文件 API 时，可参考 **百度网盘 MCP Server** 和 **PicMan** 的实现思路。
- 多设备文件同步场景可参考 **Obsidian 百度网盘同步插件** 的冲突处理与加密设计。
- 第三方项目请自行审查其许可证、安全性与维护状态，再决定是否复用代码。
</details>

[⬆️ 返回目录](#-目录)
---
*📝 备注：点击上方名称即可跳转到对应的 GitHub/Gitee 仓库。*
