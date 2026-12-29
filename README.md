# 掌中酒馆 APK 更新

## 最新正式版 1.8.0

[下载 ARM64 安装包](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.8.0/pocket-tavern-1.8.0-arm64.apk) · [SHA-256 校验](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.8.0/SHA256SUMS.txt) · [手机更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)

适用于 Android 8.0 及以上的 ARM64 手机。版本代码 42，包名 `cn.jiang.pockettavern`。签名与 1.7.2（41）一致，可保留原应用覆盖升级。

### 怎样更新

1. 保存草稿、临时聊天和正在编辑的内容。先到「设置 → 存储与备份」导出资料，确认备份可用。
2. 进入「设置 → 应用更新」，点「检查版本」。看到 1.8.0 后选择「下载并更新 → 下载并校验」。
3. 校验通过后点「继续更新」，按 Android 系统提示确认安装。如果系统要求允许从此来源安装应用，请核对来源后再确认。
4. 升级后首次打开需要解压和核对资源，请等待完成，再打开原有聊天检查记录和书签。

保留原应用，不要卸载或清空数据。使用自定义更新源的用户可检查是否已切回默认源。如果 GitHub 下载不稳定，可从本页下载完整 APK 覆盖安装。出现签名冲突时请停止安装，参考[历史签名迁移说明](https://github.com/ruoruo43/pocket-tavern-updates/blob/main/MIGRATION-1.5.8.md)。

### 首次打开与恢复

更新后的第一次启动会替换并校验运行资源。一次 Android 15 模拟器覆盖测试中，首次打开出现系统无响应提示，选择“等待”后仍反复出现。关闭应用后重新打开，旧聊天可正常读取。尚未确认 ARM64 实体手机有同样现象。遇到这种情况请先等待，若反复提示可关闭应用后重新打开，保留原应用和数据。

### 有哪些变化

- **首页与设置**　重新排版角色封面、最近聊天、资料库、连接和备份页。新用户默认星夜主题，已有配色选择会保留。可选星夜、月白、青瓷。
- **聊天与阅读**　点顶部放大镜可切换较早或较新的搜索结果。远距离定位会分批加载，支持停止和回到原处。隐藏最近聊天的预览后，搜索不会命中被隐藏的正文。
- **资料库**　可按文件大小排序，聊天记录可筛选单聊和群聊。小型角色库优先加载符合条件的本地原图。
- **流式回复**　修复相邻内容到达太快时，第二段可能要等下一段到达才显示的问题。改进中转服务不同换行方式和模型列表分片的兼容性。
- **备份**　旧聊天的换行处理与读取逻辑统一。当所有候选资料都无法读取时停止备份，避免空快照淘汰旧副本。如果有跳过的文件，请检查备份结果。

### 版本核对

完整 APK 共 194,381,520 字节，SHA-256 为 `4b861d21d70301cd2d8cb5649f6c932f2493c71b86c08f57abef026f392951ed`。

内核为 SillyTavern 1.20.1，保留原有预装扩展和数据格式。旧版调整过的图片、世界书和模型设置会沿用。使用 AI 时，相关对话和角色设定会发送到你选择的服务。请只启用可信来源的卡片脚本和扩展。

已核对 ARM64 包签名及运行资源，在 Android 15 x86_64 模拟器使用同签名对照包验证覆盖升级和旧聊天保留。未在 ARM64 实体手机或真实付费模型上验收。APK 运行资源保留对应程序代码及各组件许可。

<details>
<summary>历史版本及当时的验证说明</summary>

## 历史正式版 1.7.2

[下载 ARM64 安装包](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.7.2/pocket-tavern-1.7.2-arm64.apk) · [发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.7.2) · [校验文件](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.7.2/SHA256SUMS.txt) · [应用更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.7.2/update.json)

版本代码 **41**，包名 `cn.jiang.pockettavern`，安装包共 194,008,784 字节。请使用原生 ARM64 手机。安装要求为 Android 8.0 及以上，建议更新系统 WebView。沿用 1.6.1（38）、1.7.0（39）和 1.7.1（40）的正式签名。

### 升级前先备份

先保存草稿和临时聊天，在「设置 → 存储与备份」导出资料。保留旧应用，进入「设置 → 应用更新 → 检查版本」，选择「下载并更新」，点击「下载并校验」，通过后再按提示确认安装。也可下载完整 APK 直接覆盖安装。请勿先卸载或清除数据。

旧世界书可以继续使用。编辑角色筛选条件后会采用新版格式，旧内核可能读不出修改后的规则。请保留升级前的备份。

### 这次修复了哪些启动问题

- 应用启动时会检查运行库、证书和关键文件。发现缺失或损坏时从安装包修复受管目录，保留聊天、角色和用户扩展。解压时节省了一份临时压缩包的空间。
- 本地服务就绪前，应用使用不含登录凭据的请求确认服务身份。发生端口冲突或依赖缺失时，最多自动尝试恢复一次。
- 页面加载中断时可以手动重试。读取设置失败时先暂停，避免用默认值覆盖原设置。

如果一直无法进入首页，请先检查可用空间，更新或启用 Android System WebView 或 Chrome，再打开酒馆。遇到资源校验失败，可重新下载本版 APK 并覆盖安装。部分 x86 模拟器可以安装 ARM64 包，却无法运行其中的服务。遇到转译错误请改用原生 ARM64 设备，保留已有数据。

### 更新后检查一次图片设置

**从首页进入「设置 → 阅读与显示」，查看「显示回复图片」。** 新用户默认关闭。旧版助手可能打开过该选项，升级会保留已存的设置。有单独偏好的角色或群聊，请进入对应聊天核对。外部图片可能访问原服务器。

预装酒馆助手 4.13.2 的版本标记为 `b508e04`。助手提供六项离线帮助，进入带歌单的聊天时不再预加载外部音频。新用户默认沿用原预设的上下文和世界书预算。自行改动或更换过来源的助手副本会保留，请单独检查。应用的「自动检查新版」由「设置 → 应用更新」控制。使用在线模型时，相关对话和设定会发送到你选择的服务。

### 手机端常用操作

| 想做什么 | 从哪里开始 |
| --- | --- |
| 快速选角色 | 首页「选择角色」按名称或文件名查找，点图钉收藏 |
| 隐藏最近的消息 | 点「最近的聊天」旁的盾牌。标题和角色名仍会显示 |
| 回看长对话 | 聊天顶部点放大镜查找原文、消息编号和备注，给剧情节点加书签 |
| 掷骰判定 | 从输入框左侧菜单打开「掷骰子」，在本机掷出结果，按需追加到草稿 |
| 管理回复图片 | 在首页的「设置 → 阅读与显示」调整全局默认值。打开聊天后可单独设置当前角色或群聊 |
| 查看助手变化 | 预装酒馆助手的「扩展信息 → 查看本版说明」可离线阅读，按需打开更新中心 |
| 找插件 | 首页右上角方格打开扩展市场，查看「精选」或「已安装」 |

本版使用 [SillyTavern 1.20.1](https://github.com/SillyTavern/SillyTavern/releases/tag/1.20.1)，预装酒馆助手 4.13.2、提示词模板 1.17.10.1 和跑团骰子 2.0.0。随手笔记、剧情时间线等精选项可按需安装。市场默认读取本地目录，确认联网安装前请核对作者、来源与目标提交。扩展和角色卡脚本可能读取聊天或发起网络请求。书签备注会随聊天导出，不会加入提示词。

### 版本核对

安装包的 SHA-256 为 `0268f40c6fd5be68f43f3595a487bf3918e6a3390ab2d5068b8a71e179a2acbf`。

- 41 组回归检查通过，已从公开链接匿名下载并核对整个 APK。旧版客户端能查到 1.7.2，更新后不会重复提示。
- 在 Android 16 的 4 KB 和 16 KB 内存页模拟器上，界面测试使用 x86_64 运行库和临时签名。完成新装和 1.7.1 覆盖升级，并从四类故障中恢复，书签和聊天仍可读取。关闭网络后可以启动、查看历史聊天和本机插件列表。
- 正式包内的 ARM64 服务在独立的 4 KB 和 16 KB 页环境中运行通过，验证了插件、中文聊天读写和重启。原签名 APK 在测试用 x86 模拟器上仍遇到 ARM 转译限制。
- 尚未在 ARM64 实体手机、真实模型或生图服务上验证。本版扫描未检出威胁，生产依赖审计未命中已知公告。第三方脚本、导入内容及未来更新需要单独评估。

APK 内保留相应的运行源码和许可。酒馆助手适用 PolyForm Noncommercial 1.0.0。

## 历史正式版 1.7.1

[下载 ARM64 安装包](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.7.1/pocket-tavern-1.7.1-arm64.apk) · [发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.7.1) · [校验文件](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.7.1/SHA256SUMS.txt) · [应用更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.7.1/update.json)

版本代码 **40**，包名 cn.jiang.pockettavern，安装包共 193,939,071 字节。最低安装要求为 Android 8.0、ARM64。建议使用较新的系统 WebView。沿用 1.6.1（38）和 1.7.0（39）的正式签名。

### 本次隐私修订

1.7.0 的预装助手启动时会向 GitLab 请求公开版本清单。**1.7.1 已取消这次请求**，打开助手信息和阅读本版说明也无需联网。助手版本号仍为 4.13.2，扩展市场里本版预装提交的开头为 `8c23a5e`。自行修改过或切换过来源的助手会保留原副本，请分别核对。

应用自己的「自动检查新版」可以在「设置 → 应用更新」中调整。手动检查会访问所设更新源。使用在线模型时，相关对话和角色设定会发往你选择的服务。

### 升级前先备份

先保存草稿和临时聊天，在「设置 → 存储与备份」导出资料。保留旧应用，进入「设置 → 应用更新 → 检查版本」，选择「下载并更新」，点击「下载并校验」，通过后再按提示确认安装。也可下载完整 APK 直接覆盖安装。请勿先卸载或清除数据。

旧世界书可以继续使用。编辑角色筛选条件后会采用新版格式，旧内核可能读不出修改后的规则。请保留升级前的备份。

### 手机端新功能

| 想做什么 | 从哪里开始 |
| --- | --- |
| 快速选角色 | 首页「选择角色」按名称或文件名查找，点图钉收藏 |
| 隐藏最近的消息 | 点「最近的聊天」旁的盾牌。标题和角色名仍会显示 |
| 回看长对话 | 聊天顶部点放大镜查找原文、消息编号和备注，给剧情节点加书签 |
| 掷骰判定 | 从输入框左侧菜单打开「掷骰子」，在本机掷出结果，按需追加到草稿 |
| 查看助手变化 | 预装酒馆助手的「扩展信息 → 查看本版说明」可离线阅读，按需打开更新中心 |
| 找插件 | 首页右上角方格打开扩展市场，查看「精选」或「已安装」 |

内核更新至 [SillyTavern 1.20.1](https://github.com/SillyTavern/SillyTavern/releases/tag/1.20.1)，预装酒馆助手 4.13.2、提示词模板 1.17.10.1 和跑团骰子 2.0.0。随手笔记、剧情时间线等精选项可按需安装。市场默认读取本地目录，确认联网安装前请核对作者、来源与目标提交。扩展和角色卡脚本可能读取聊天或发起网络请求。书签备注会随聊天导出，不会加入提示词。

### 版本核对

安装包的 SHA-256 为 `0224d3eec63a45ea5a52a2a0460c9e8d7057804a0b47ef4138825c9a58d06320`。

- 36 组回归检查通过。已从公开链接匿名下载并核对完整 APK。关闭通知权限的 1.7.0 测试客户端能手动发现 1.7.1 并下载。1.6.1 和 1.7.0 的更新逻辑均识别到版本 40，1.7.1 手动检查未重复提示。
- Android 15 模拟器使用独立签名和 x86_64 运行库，验证 1.7.0 覆盖到 1.7.1，重启后仍可读取聊天、收藏、书签和世界书。
- 原签名 ARM64 APK 已验证从 1.6.1 经 1.7.0 覆盖到 1.7.1。Android 8.1 全系统模拟器及 Android 15 的 x86 转译环境中，三个版本均未完整启动。
- 正式 APK 内的 ARM64 后端另在独立用户态模拟中运行，读取了 1.7.0 保存的中文聊天。配套浏览器测试完成首页、角色、插件和本地说明操作，测试期间网页未请求外部 HTTP 服务。此项未接入 Android 原生更新组件。
- 未在 ARM64 实体手机、真实模型或生图服务上验证。本次恶意软件扫描无检出，生产依赖审计未命中已知漏洞。后续下载的脚本和未知风险仍需单独评估。

APK 内保留相应的运行源码和许可。酒馆助手适用 PolyForm Noncommercial 1.0.0。

---

## 历史正式版 1.7.0

[下载 ARM64 安装包](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.7.0/pocket-tavern-1.7.0-arm64.apk) · [发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.7.0) · [校验文件](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.7.0/SHA256SUMS.txt) · [应用更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.7.0/update.json)

安装要求为 Android 8.0 及以上的 ARM64 手机。建议先更新系统 WebView。版本代码 39，包名 cn.jiang.pockettavern。沿用 1.6.1（38）签名，安装包共 193,939,071 字节。

### 升级前先备份

先保存草稿和临时聊天，在「设置 → 存储与备份」导出资料。保留旧应用，进入「设置 → 应用更新 → 检查版本」，选择「下载并更新」，点击「下载并校验」，通过后再按提示确认安装。也可下载完整 APK 直接覆盖安装。请勿先卸载或清除数据。

旧世界书可以继续使用。编辑角色筛选条件后会采用新版格式，旧内核可能读不出修改后的规则。请保留升级前的备份。

### 手机端新功能

| 想做什么 | 从哪里开始 |
| --- | --- |
| 快速选角色 | 首页「选择角色」按名称或文件名查找，点图钉收藏 |
| 隐藏最近的消息 | 点「最近的聊天」旁的盾牌。标题和角色名仍会显示 |
| 回看长对话 | 聊天顶部点放大镜查找原文、消息编号和备注，给剧情节点加书签 |
| 掷骰判定 | 从输入框左侧菜单打开「掷骰子」，在本机掷出结果，按需追加到草稿 |
| 找插件 | 首页右上角方格打开扩展市场，查看「精选」或「已安装」 |

内核更新至 [SillyTavern 1.20.1](https://github.com/SillyTavern/SillyTavern/releases/tag/1.20.1)，预装酒馆助手 4.13.2、提示词模板 1.17.10.1 和跑团骰子 2.0.0。随手笔记、剧情时间线等精选项可按需安装。市场默认读取本地目录，确认联网安装前请核对作者、来源与目标提交。扩展和角色卡脚本可能读取聊天或发起网络请求。书签备注会随聊天导出。

### 版本核对

安装包的 SHA-256 为 `9a2592ac1f8281e9d941c75dccdf3a34300b361415fae4c9db6aeec87bacf70c`。

- 36 组回归通过。已从公开链接下载并核对整个安装包。1.6.1 更新中心可识别新版。
- Android 15 模拟器使用独立签名和配套的 x86_64 运行库，完成界面操作、覆盖升级和重启测试。
- 在 ARM64 模拟器中，原签名 APK 从 1.6.1 覆盖安装到 1.7.0。Android 8.1 全系统模拟器上两个版本均未能完整启动。
- 另用 ARM64 用户态模拟器运行正式包内的原始后端，已验证登录保护和插件资源读取，保存的中文聊天在重启后仍可读取。
- 尚未在 ARM64 实体手机或真实模型服务上验证。

APK 内保留相应的运行源码和许可。酒馆助手适用 PolyForm Noncommercial 1.0.0。

---

## 历史正式版 1.6.1

[下载 ARM64 APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.6.1/pocket-tavern-1.6.1-arm64.apk) · [发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.6.1) · [应用内更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)

手机底栏进入「设置 → 应用更新 → 检查版本」，点「下载并更新」。确认下载并校验后，点「继续更新」，按 Android 提示安装。请先保存临时聊天和草稿，保留旧应用。1.6.0（36）和 1.6.1 首版（37）都可直接覆盖升级。已安装 1.6.1（38）的设备无需重复更新。

- 简洁模式启动时可以先选角色，准备好后自动进入聊天。再次点击可取消。
- 长对话按篇幅分批显示，翻到顶部可继续查看历史。优化流式回复时的打字、滚动、剧情记忆和预览刷新。
- 适用于 Android 8.0 及以上 ARM64 手机。版本代码 38，安装包共 193,246,847 字节。包名与 1.6.0 正式版相同，沿用原签名。

APK 的 SHA-256 为 `dbaec5d4f5402699d1aae8b59dc7104985013d5639c6537e80aa61fdad30b104`。

---

## 历史正式版 1.6.0

[下载 ARM64 APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.6.0/pocket-tavern-1.6.0-arm64.apk) · [发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.6.0) · [应用内更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)

在手机上打开「设置 → 应用更新 → 检查版本」，点「下载并更新」。校验通过后点「继续更新」，按 Android 提示确认安装。1.5.28 正式版可直接覆盖，保留已保存的角色、聊天和设置。请勿卸载旧版。若提示有草稿或临时聊天，请先保存，再打开普通角色会话进行更新。

- 首页、聊天、资料库、连接和设置已重构。新增最近聊天搜索、角色封面与列表切换、角色排序和设置搜索。
- 前端库改在打包时编译。修复首次打开误报删除、剧情记忆刷新冲突和角色默认预设被意外覆盖的问题。
- 适用于 Android 8.0 及以上的 ARM64 设备。版本代码 36，安装包共 193,209,983 字节。已安装相同版本代码的设备无需重复更新。

APK 的 SHA-256 为 `fbd54d0e767df7934ba178a0640b2d5eca8fbca1a513d24ec675a3807bcd005c`。

已用默认更新地址验证 1.5.27 和 1.5.28 可发现新版，匿名下载的 APK 通过签名和完整性校验。Android 15 模拟器使用 x86_64 对照包验证覆盖升级，ARM64 实体手机尚未实测。

---

## 历史正式版 1.5.28

手机底栏打开「设置 → 应用更新 → 检查版本」，点「下载并更新」后按 Android 提示确认安装。1.5.27 和 1.5.28 本地试用包可覆盖升级。安装包适用于 Android 8.0 及以上的 ARM64 设备。

[下载 ARM64 APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.5.28/pocket-tavern-1.5.28-arm64.apk) · [发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.28) · [应用内更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)

版本代码 35。APK 大小 192,427,568 字节，SHA-256 为 `81d36b6ce2f21014ee926e3a913f8c1c61b4e0cb1c9909b57d9beda90eb0569e`。

SillyTavern 核心更新到 1.19.1，预装酒馆助手更新到 4.12.2，预装提示词模板补回本地 EJS Worker，显示版本为 1.17.9。在「设置 → 技能」可以安装、启用、停用或卸载写作技能，并按需选择参考文档。

26 组回归通过，包含 616 项单元测试。ARM64 真机安装及真实模型调用待验收。

---

## 历史正式版 1.5.27

手机打开「设置 → 应用更新 → 检查版本」，可以从 1.5.26 直接覆盖升级。安装包适用于 Android 8.0 及以上的 ARM64 设备。

[下载 ARM64 APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.5.27/pocket-tavern-1.5.27-arm64.apk) · [发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.27) · [应用内更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)

版本代码 33。APK 大小 192,120,368 字节，SHA-256 为 `41a2ba08855f129eefbce08386ac396dcb77ed0142b4f51221de5ef65f25ad90`。

重做聊天、资料库、连接和设置界面，换用随应用离线加载的 Phosphor Icons。角色库和画廊分批加载，修复了冷启动、备份列表刷新和聊天记忆召回摘要问题。

25 组回归通过，包含 609 项单元测试。Android 11 x86_64 对照包验证了覆盖安装、冷启动和测试资料保留。完整页面操作在 Chromium 验证。ARM64 真机、真实模型和生图服务待验收。

---

## 历史正式版 1.5.26

手机内可通过「设置 → 应用更新 → 检查版本」升级。Android 8.0 及以上 ARM64 设备可用，沿用 1.5.25 签名。

[下载 ARM64 APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.5.26/pocket-tavern-1.5.26-arm64.apk) · [发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.26) · [应用内更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)

版本代码 32，APK 大小 192,103,687 字节，SHA-256 为 `c510e5160c7b032ab5fcbc23fefd96a2f78bc3ceb65e00f3ce6e32a28e736858`。

新增世界书批量管理、画廊与固定生图、生图来源切换、本地 JSON 备份和恢复、配色、分支记忆及更新提醒。

已通过 24 组回归及 603 项单元测试。Android 15 x86_64 模拟器检查了覆盖升级保留角色、本地备份和恢复。ARM64 真机和实际生图服务待验收。

---

## 历史正式版：1.5.25

[下载 ARM64 APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.5.25/pocket-tavern-1.5.25-arm64.apk) · [正式发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.25) · [应用内更新清单](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)

版本代码 31，192,066,823 字节。APK SHA256 为 `cc0fc1c4edec267238e7fc7e0212e1e346d45158902335e2d1e678c17ddd2d63`。

- 统一聊天、资料库、连接、设置及存储等页面的字号、间距、导航和按钮布局。
- 长聊天可一键跳到最新消息。流式更新减少重复处理历史消息，安全预览卡片随对话保留。
- 资料和存储加载失败可就地重试。图片设置保存期间保护草稿，保存后可继续对话。

Android 15 x86_64 模拟器从 1.5.24 覆盖升级，本次通过 36 项验收。BUZZ 的 gemini-3.8-flash 在此次真实测试遇到上游无正文和 HTTP 502。模拟器本地重放已验证错误提示、停止等待和下一条正常发送。

沿用 1.5.24 正式签名，可在同签名版本上覆盖安装。

---

## 历史正式版：1.5.24

[下载1.5.24完整ARM64 APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.5.24/pocket-tavern-1.5.24-arm64.apk) · [正式发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.24)

版本代码30，192062727字节。SHA256：99a2ed6d251e16566d681992766539f50cccb2c37f03d90f4cb6e94db0b1edd6。

- 中转站JSON返回兼容UTF-8 BOM，流式和非流式路径一致；累计原始字节，避免分片越多反复扫描整个缓冲区。
- 图片设置保存纳入共享忙态；保存未结束时保护生成、原生导航、控件与草稿，保存成功或失败后恢复。
- 每次生成的首段有效输出立即绘制；空白或元数据不消耗正文首绘，后续输出仍遵守FPS节流，取消后不迟绘。

本版新鲜完整回归：24组发布检查、578项单元测试（0跳过）、4项导出、1510项原生断言、294项生产文件绑定，以及31项Android同业务包检查通过。设置与回复图片保存竞争采用本地产生的合成世界书及受控HTTP暂停作浏览器验收；详细环境、升级保留资料、流式兼容、取消恢复和实际服务范围以本版私有验收报告为准。

沿用现有正式签名，可覆盖同签名版本保留资料。ARM64真机、长期运行与真实图片生成未验收；模拟器及真实服务结论仅限本版实际报告范围，历史结果不代表当前验收。

Android15 x86_64模拟器直接从正式1.5.23升级，保留角色、聊天、世界书、笔记、两连接和阅读偏好。卡片在后续正文发送前显示，24段持续更新；实际图片保存保护原生导航、生成与草稿。2026-11-03原BUZZ域名和gemini-3.8-flash四次中性实际聊天均HTTP200、有可见正文，冷启动无需重填密钥。首轮HTTP502及后续诊断均在私有报告保留；服务可用性仅代表当次实测。

应用内固定更新清单：[update.json](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)。完整源码、详细验收与历史签名保存在私有开发仓库；保留开源许可证。

---

以下为1.5.23及更早历史说明，按当时版本理解：

### 历史正式版：1.5.23

[下载1.5.23完整ARM64 APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.5.23/pocket-tavern-1.5.23-arm64.apk) · [正式发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.23)

版本代码29，192062727字节。SHA256：142aec7aed9ad35f24b8c9a0e435c6aaa5fdae92345d55105a9d0ea76bcda8dd。

- 空结构heartbeat不再延长有意义输出的等待时间；流式解析兼容逐字节BOM及单请求收尾。
- 100卡片、100条height消息负载中，消息source比较由10000次降至100次、监听器由100个降至1个。
- 原生下载取消后异步关闭属于本次任务的资源，避免关闭动作阻塞取消响应。
- 原生APK构建输入绑定Java、Manifest、资源和构建配方，并核对APK资产、构建报告、当前输入及发布检查。
- 设置检查点保存开始即同步禁用世界书等控件，保存结束恢复；避免忙碌期间世界书假勾选或点击操作丢失。
- 回复图片开关同时遵守设置检查点和自身保存忙态；重叠操作结束前保持禁用，完成后实际切换可持久保存并保留草稿。

本版新鲜完整回归：24组发布检查、567项单元测试（0跳过）、4项导出、1510项原生断言、290项生产文件绑定，以及27项Android同业务包检查通过。设置与回复图片保存竞争采用本地产生的合成世界书及受控HTTP暂停作浏览器验收；详细环境、升级保留资料、流式兼容、取消恢复和实际服务范围以本版私有验收报告为准。

沿用现有正式签名，可覆盖同签名版本保留资料。ARM64真机、长期运行与真实图片生成未验收；模拟器及真实服务结论仅限本版实际报告范围，历史结果不代表当前验收。

应用内固定更新清单：[update.json](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)。安装包与更新JSON均使用固定SHA256和字节数；发布后需重新下载完整APK校验。

完整对应源码、签名历史及详细验收资料保存在私有开发仓库，不把GitHub自动Source code ZIP当作完整源码。保留各开源组件许可证。

---

以下为1.5.22及更早版本的历史说明，按当时版本理解：

## 历史资料：1.5.22

### 历史正式版：1.5.22

[下载1.5.22完整ARM64 APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.5.22/pocket-tavern-1.5.22-arm64.apk) · [正式发行说明](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.22)

版本代码28，192058554字节。SHA256：95c27360a16272d0d54954a5d0f37ca29b2f13fe92d715e47852e66151ad9332。

- 通知拒绝后不反复自动询问；权限或存储异常不阻断本地服务启动。
- 常规完整静态卡片保留流式浏览状态，前后正文同步字号、行距和排版；动态卡、自定义嵌套与普通代码复制控件保留原兼容路径。
- 多卡片刷新减少重复扫描：500卡片/1000消息负载中，全局Map访问500500→500，保留断开节点清理。

22组发布检查、518项单元0跳过、4项导出、1178项原生断言、75项包内生产文件核对通过；最终Android15 x86_64同业务包完成22项检查。正式1.5.21直接升级保留原资料，实际卡片HTTP流式24段保持上下文，等待可停止并恢复发送，全新安装拒绝通知及冷启动通过。2026-11-02使用原BUZZ连接gemini-3.8-flash完成4次真实聊天，均HTTP200、有可见正文且发送状态恢复。

ARM64真机、长期运行与真实图片生成未验收；真实服务结果仅代表当次测试。沿用1.5.8至1.5.21签名，可直接覆盖同签名版本保留资料。

应用内固定更新清单：[update.json](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json)。安装包与更新JSON均使用固定SHA256和字节数；发布后需重新下载完整APK校验。

完整对应源码、签名历史及详细验收资料保存在私有开发仓库，不把GitHub自动Source code ZIP当作完整源码。保留各开源组件许可证。

---

以下为1.5.21及更早版本的历史说明，按当时版本理解：

## 历史资料：1.5.21

本仓库提供 Android ARM64 安装包、更新清单与校验说明。开发源码、签名备份和详细验收资料保存在私有开发仓库。

### 历史正式版：1.5.21

[下载1.5.21完整APK](https://github.com/ruoruo43/pocket-tavern-updates/releases/download/v1.5.21/pocket-tavern-1.5.21-arm64.apk) · [发行说明与校验](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.21)

本版将聊天、资料库、连接、设置整理为四个固定一级入口。资料库集中管理角色卡、世界书和聊天记录；连接独立管理 API；存储与备份归入设置。设置按用途分组，应用更新和扩展管理可从设置直接进入。

统一系统返回与页面父级，保留资料库查询和阅读位置、聊天草稿及未保存连接。同一管理页切换不堆积历史；未保存连接跨页前保留确认；聊天恢复失败时保护设置深链。沿用1.5.20中转错误正文截止、资源释放和长聊天优化，核心、扩展、依赖与签名保持原已验证版本。

21组回归、518项单元（0跳过）、4项导出、1161项原生断言、23项Android15 x86_64安装验收及75个APK生产文件核对通过。模拟器完成同签名1.5.20覆盖升级和冷启动，原聊天、角色、世界书、笔记及显示偏好保留；本地模拟中转的流式及非流式聊天均有正文。安全卡片、名字旁问号处理、图片入口均检查通过。

2026-11-02补充真实服务验收：使用原BUZZ地址 https://api.buzzgw.com/v1 与gemini-3.8-flash，连续两次流式、一次非流式、冷启动后流式共四次实际聊天均有可见正文，约3.97–4.71秒，生成结束且无前端错误，冷启动无需重填密钥。非流式原回复包含换行，按原文保留；未发现应用端无输出故障，未修改安装包。此结果仅代表本次环境和时间；ARM64真机、长期运行及真实生图仍待验收。

Android8.0+ / ARM64，versionCode27。沿用1.5.8–1.5.20签名，可保留资料覆盖安装。旧1.5.6/1.5.7按[迁移说明](MIGRATION-1.5.8.md)备份迁移。

APK：192054458字节。SHA256：e0e8a3e5cc79f9f8c24165d1a0d22dec9a67c31edd1ef099c4ff65e028c540e9

## 更新与功能入口

- 底部四入口：聊天 / 资料库 / 连接 / 设置。
- 应用更新：设置 → 应用更新。
- 扩展管理：设置 → 扩展管理。
- 存储与备份：设置 → 存储与备份。
- 图片生成与识别：聊天设置 → 图片前端；生图需要可用服务配置。
- [最新正式发行页](https://github.com/ruoruo43/pocket-tavern-updates/releases/latest)。
- 固定更新源：https://github.com/ruoruo43/pocket-tavern-updates/releases/latest/download/update.json

更新器核对大小、SHA256、包名、版本和证书，再交给Android确认安装。请先保存聊天与草稿。安全预览保留静态结构并隔离原卡脚本；复杂交互取决于对应兼容模式和扩展。

## 历史版本

[1.5.20：中转与长聊天稳定性](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.20) · [1.5.19：设置搜索与行距](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.19) · [1.5.18：界面重组](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.18) · [1.5.17：运行环境与记忆缓存](https://github.com/ruoruo43/pocket-tavern-updates/releases/tag/v1.5.17)

应用不附带AI账号、API密钥、私人卡片、聊天或生图服务。SillyTavern及预装扩展保留各自许可证，APK运行资产包含对应源码和许可。

</details>
