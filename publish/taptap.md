# TapTap H5 小游戏上线

网页游戏上 TapTap 走「H5 小游戏」通道：游戏原样是网页，平台在 WebView 里跑它，不用引擎适配、不用接 TapTap 登录（登录硬要求只写在普通小游戏侧）。本文是从零到过审发布的完整工作流，2026-11-27 以 qtgame-tycoon 实测走通至提审（审核中）；物料规格与审核红线的单一事实源是量潮游戏研发图书馆 `data/library/taptap/`，本文只概括流程与卡点。

## 工作流

### 1. 开发者认证

注册开发者免审，但不能提审、最多建 2 个「未发布」游戏——要上线必须转认证开发者：个人（厂商名称 + 身份证）或企业（营业执照 + 认证公函，官方模板盖真实公章，不支持电子公章），审核 2 个工作日；公函有效期一年，每年更新。

### 2. 创建游戏

开发者中心「创建游戏」，游玩提供方式选「小游戏」。**创建时把包体类型选上**：没选类型时上传 H5 包报 422「该应用类型不支持上传 H5 包体…创建时未选择类型」，补救是 `taptap-cli qualification save-qualification-draft` 存 `app_features.package_types:["h5"]` 再传。

### 3. 构建与上传包体

`npm run build:taptap` 出 `dist/` → 打 zip，**根下只有一个游戏文件夹、`index.html` 在该文件夹第一层**（与直觉的平铺相反）→ `taptap-cli upload-h5-package <zip> --screen-orientation <0横|1竖> --dry-run`，看 `archive_preflight.violations` 为空再 `--yes` → `app select-package` 绑主包位。上传成功 ≠ 绑定，漏绑定提审时包体是空的。

### 4. 商店资料

名称、类型、简介、开发者的话、图标、宣传图（16:9）、截图至少 3 张、首页推荐素材与推荐语。写入用 `app save-changes`，read-before-write：`app get-module` 取 `current_value` 当 `expected`，先 `--dry-run` 再 `--yes`；图片值必须 `{url, info}` 且 info 五项（size/format/width/height/image_ave.rgb）齐全，缺一项 400；首页推荐语上限 25 字。

### 5. 分发状态与动态必填

分发状态字段 `region_flag_android/ios`，H5 可选 android `[1,3,4]`、iOS `[1,3,0]`，「提供游玩」= android 4 / iOS 0。**置为提供游玩会就地触发两项必填**：实机录屏（≥15 秒、前 5 秒展示核心玩法、无配音无字幕、不露设备 UI）→ 上传竖版录屏后又触发 1:1 宣传图（1440×1440、主体与横版一致）。触发链在预检里以 `MISSING_REQUIRED` 现形，按序补即可。

### 6. 资质

无内购免版号（[小游戏审核规范](https://developer.taptap.cn/minigameapidoc/tap-operation/operation-standards/review-standards/) 1.1.1「无版号游戏不得包含内购计费内容」）。要办的：

- 五项判断事实（需联网 / 内购 / 文字剧情 / AI 内容 / IP 授权）
- AI 接入声明：不提供 AIGC 服务时最小输入即可（`provide_aigc_service=false` + 包体类型）
- 适龄分级 8/12/16、隐私合规：都是 save → submit 的独立审核，`approved` 才生效；隐私声明在开发者中心网页保存（平台统一托管，一道判断题「是否收集用户隐私」），CLI 无保存命令，保存后 `prepare-mini-app-privacy` 出扫描报告 → `submit-mini-app-privacy` 提交
- 前置备案：官方口径「上线前需完成」、全程约 20 个工作日——是否真卡以 `app precheck-review` 为准，被列进 blocker 再倒排启动，别提前派活也别抱侥幸

### 7. 预检与提审

`taptap-cli app precheck-review` 返回的 blockers/warnings 就是真实卡点，别拿文档猜 → 零 blocker 后 `app submit-review --data '{"release_schedule":{"kind":"immediate"}}'` → `app list-versions` 读回 `reviewing`。首审官方预计 1–3 日、更新版本预计 1 日内；过审按档期发布，立即档即过审即上线。

### 8. 发布后与更新

查状态：`app list-versions`（status）或开发者中心「版本记录」，MCP `get_app_status`（0 未发布 / 1 审核中 / 2 审核失败 / 3 已上线）。更新发版重复第 3–7 步：版本号用当天日期、避开已上线与在审版本，新包 ready 后换绑主包位。

## 工具

官方 `taptap-cli`（`npm i -g @taptap/cli`，设备码扫码登录；skill 内嵌在二进制里，`taptap-cli skills read <name>` 即读，不必往仓库装文件）。MCP `@taptap/instant-games-open-mcp` 的上传/发布通道已废弃——实测返回「H5 游戏发布已迁移至官方 TapTap CLI」，只剩查询。

## 时长备忘

认证 2 个工作日 → 资料与素材半天 → 三项资质独立审核与版本审核并行 → 首审 1–3 日 → 过审即发布。唯一可能的大头是前置备案：20 个工作日，且必须在上线前完成。
