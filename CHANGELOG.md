# 更新日志 / Changelog — `ww-auto-model-extractor-skill`

所有重要变更均遵循 [语义化版本规范 (SemVer)](https://semver.org/) 与 [约定式提交 (Conventional Commits)](https://www.conventionalcommits.org/)。  
*All notable changes follow Semantic Versioning and Conventional Commits.*

---

## [0.2.1] - 2026-12-15

### 中文更新说明（双仓 `v0.2.1` 同源同步、动态版本 UA 与自检规则升级）
- **与独立 DSH 插件仓（`dsh-ww-auto-model-extractor v0.2.1`）保持核心同源同步**：
  - 同步升级共享引擎版本号至 `0.2.1`（`core/version.py`、`PIPELINE_MANIFEST.json`、`SKILL.md`、`AGENT_START_HERE.md`、`README.md` 与 `docs/` 全套指引）；
  - `core/env_bootstrap.py` 的 HTTP `User-Agent` 改为从 `CORE_VERSION` 动态生成，避免后续发版时版本标识脱节；
  - 共享自检引擎 `core/self_audit.py` 与 `tests/test_pipeline_suite.py` 同步强化对 DSH `0.3.0` / Cordis `4.2` 清单、双语 `meta.detail` 与已移除 API 的校验规则及回归单测（Python 单测总计 **31 项** 全绿）。
- **双仓文档与升级指引同步**：
  - 同步更新 `docs/USER_GUIDE_AND_NOTICES.md` 与 `docs/UPDATING_AND_RELEASE_GUIDE.md`，补充关联 DSH 插件版对 `0.3.0-rc.2+`（Cordis 4.2 / Node `24.22.3+`）的适配与更新说明。

### English Release Notes (Dual-Repo `v0.2.1` Core Parity, Dynamic `User-Agent` & Self-Audit Hardening)
- **Core Parity with Companion DSH Plugin (`dsh-ww-auto-model-extractor v0.2.1`)**:
  - Bumped shared core and manifest versions to `0.2.1` across `core/version.py`, `PIPELINE_MANIFEST.json`, `SKILL.md`, `AGENT_START_HERE.md`, `README.md`, and `docs/`.
  - Updated `core/env_bootstrap.py` to derive its HTTP `User-Agent` dynamically from `CORE_VERSION`.
  - Synced upgraded `core/self_audit.py` and `tests/test_pipeline_suite.py` (31 Python unit tests passing) with DSH `0.3.0` / Cordis `4.2` manifest, `meta.detail`, and removed-API checks.
- **Documentation Sync**:
  - Updated `docs/USER_GUIDE_AND_NOTICES.md` and `docs/UPDATING_AND_RELEASE_GUIDE.md` for `v0.2.1` release artifacts and companion DSH `0.3.0-rc.2+` compatibility notes.

---

## [0.2.0] - 2026-12-02

### 中文更新说明（贴图非预乘像素审计根因修复、卡渲 LUT/遮罩全接入与密钥原子校验加固）
- **根治 Alpha 全 0 遮罩/LUT 贴图被误判为 `all_zero_textures` 与通道预乘污染（修复 [dsh#1](https://github.com/JiuYue-sky/dsh-ww-auto-model-extractor/issues/1)，特别鸣谢 [@iamjager416](https://github.com/iamjager416) 提供逐像素复现数据与排查建议）**：
  - **OpenImageIO 非预乘直读/直写修复**：在 `core/texture_auditor.py` 读写非 HDR PNG 时显式配置 `oiio:UnassociatedAlpha = 1`，彻底消除 OpenImageIO 默认将 RGB 与 Alpha 相乘导致的双重缺陷——不仅消除 `Ramp` LUT（`*_Skin`）、`TypeMask`（`*_FTM`）、`HairUVMap`（`*_HN`）、`CommonNoiseMap`（`T_Sparkle_SDF`）因 Alpha 全 0 被归零的误判，还同步根治了低粗糙度 `_N` 拆通道（`Normal.RG` / `Metallic.B` 不再被 `Roughness.A` 预乘衰减）及面部 `_SDF` / 发丝 `_HM` 的像素统计失真。
  - **RGB / Alpha 独立分级判空与报告透传**：像素审计改为独立统计 `rgb_nz_pct`、`rgb_all_zero`、`alpha_only_zero` 与 `zero_classification`，`all_zero_textures` 仅报告真正 RGB+A 均为空白的异常贴图，并在 `stage_2.summary`、`handoff_manifest.json` 与 `DELIVERY_REPORT.md` 中新增 `alpha_only_zero_textures` 明细项；所有遮罩/LUT/法线/仅 Alpha 全 0 贴图在 Blender 均统一标定为 `CHANNEL_PACKED`。
  - **Tier 1 材质槽位识别补全**：在 `core/config_rules.py` 补全 `HairUVMap`（`hair_flow`）、`HairRamp`（`hair_ramp`）、`CommonNoiseMap`（`noise_mask`）、`RegionIDTex`（`id_mask`）、`MatCapTex`（`matcap`），防止 `T_Sparkle_SDF` 被误计入面部 `_SDF` 镜像审计。
- **Blender `WW_Toon_Showcase_Shader` 升级与 5 类关键卡渲遮罩/LUT 实装接入**：
  - 在 `core/blender_assemble.py` 为展示着色器新增 `RampShadowColor` / `UseRampShadow`、`ShadowOffset` 与 `ExtraHighlight` 输入，按 `CHANNEL_PACKED` 自动加载打包并真实接入：`Ramp`（`*_Skin` 卡通渐变阴影色带，支持按 `TypeMask.G` 材质分区选行）、`TypeMask`（`*_FTM`/`*_ID` 的 R 通道 AO 阴影偏移与 A 通道闪粉遮罩）、`HairUVMap`（`*_HN` 发丝各向异性高光流向）、`CommonNoiseMap`（`T_Sparkle_SDF` 服装闪粉细节）及面部 `SDF` 柔和阴影引导；经**爱弥斯**（`all_zero_textures` 由 6→0，内嵌并真实连线贴图由 14→26 张）、**今汐**、**莉莉** 3 轮跨角色端到端实测与视觉渲染验收零回归。
- **Stage 0 密钥写入前原子校验与临时文件零残留加固**：
  - 当宿主机 FModel 已有可用密钥而再次传入 `--keys-file` 时，Stage 0 改为先隔离探针校验（`ignore_fmodel_keys=True`）通过后再备份并写入 `AppSettings.json`，防止误传错误密钥覆盖既有可用配置；并在 `finally` 中确定性清理 `_transient_session_keys.json`。
- **新增专项回归单测**：新增 `test_alpha_only_zero_mask_textures_and_unpremultiplied_n_split_issue1` 与临时密钥清理单测（Python 单测总计 **30 项** 全绿）。

### English Release Notes (Unassociated-Alpha Pixel Audit Fix, Toon LUT/Mask Shader Wiring & Atomic FModel Key Guard)
- **Fixed False `all_zero_textures` Classification & OpenImageIO Premultiplication Corruption (Fixes [dsh#1](https://github.com/JiuYue-sky/dsh-ww-auto-model-extractor/issues/1); special thanks to [@iamjager416](https://github.com/iamjager416) for pixel-level reproduction and diagnostics)**:
  - Configured `oiio:UnassociatedAlpha = 1` on OpenImageIO PNG reads and writes in `core/texture_auditor.py`, preventing OIIO from premultiplying straight RGB by Alpha — eliminating false empty reports on `alpha == 0` mask/LUT maps (`Ramp` `*_Skin`, `TypeMask` `*_FTM`, `HairUVMap` `*_HN`, `CommonNoiseMap` `T_Sparkle_SDF`) AND fixing silent Roughness-in-Alpha premultiplication distortion during packed `_N` splitting, Face `_SDF` correlation, and `*_HM` auditing.
  - Separated `all_zero_textures` (genuinely blank RGB+A) from `alpha_only_zero_textures` (valid RGB with unused zero alpha, tagged `CHANNEL_PACKED`) across `texture_audit.json`, `handoff_manifest.json`, and `DELIVERY_REPORT.md`.
  - Added Tier 1 MI parameter mappings (`HairUVMap`, `HairRamp`, `CommonNoiseMap`, `RegionIDTex`, `MatCapTex`) in `core/config_rules.py` so sparkle noise maps are classified as `noise_mask` instead of Face `sdf`.
- **Wired Toon Ramp LUT, TypeMask, HairUVMap, Sparkle Noise & Face SDF into `WW_Toon_Showcase_Shader`**:
  - Extended `core/blender_assemble.py` to load (`CHANNEL_PACKED`), pack, and actively wire `Ramp` (`*_Skin` LUT with `TypeMask.G` zone row selection), `TypeMask` (`*_FTM`/`*_ID` AO shadow offset + sparkle gating), `HairUVMap` (`*_HN` anisotropic hair sheen), `CommonNoiseMap` (`T_Sparkle_SDF` outfit glitter), and Face `SDF` shadow cue. Verified across 3 full live character runs (`Aimisi`: `all_zero_textures` 6→0, packed & actively linked textures 14→26; `Jinxi`; `Lili`) with visual render review.
- **Atomic Validate-Before-Write FModel Guard & Transient Key Cleanup**:
  - Stage 0 now validates host-supplied `--keys-file` in isolation (`ignore_fmodel_keys=True`) before mutating existing FModel `AppSettings.json`, and always unlinks `_transient_session_keys.json` in `finally`.
- **Expanded Automated Regression Suite**: Added `test_alpha_only_zero_mask_textures_and_unpremultiplied_n_split_issue1` (30 Python unit tests passing).

---

## [0.1.2] - 2026-11-27

### 中文更新说明（本地 FModel 自动关联修复与防过度回避优化）
- **明确缺密钥时的用户操作指引**：在正式文档与暂停提示中明确写明——本插件本身不提供、也不代为搜索密钥，如宿主机尚未准备好密钥，可**先临时关闭本插件并另开新会话执行，或由宿主机手动寻找并准备好本地密钥文件**。
- **修复本机已有密钥/FModel 自动关联被过度回避与误判问题**：
  - 放宽 `detect_fmodel()` 路径与版本识别：同时兼容 FModel 指向游戏根目录（`Wuthering Waves Game`）、`Client`、`Client/Content`、`Paks` 以及字符串枚举 `UeVersion: "GAME_WutheringWaves"`，并自动过滤全零占位符；
  - 升级 `--keys-file` 引擎支持直接传入 **`.json`、`.zip`（内存只读）、`.txt`/`.key` 单密钥文件或包含密钥文件的本地目录**（直接跳过目录内的 `README.md` 等说明文档），无需宿主 Agent 手动翻查目录；
  - 检索到本机已有本地密钥配置或宿主机直接提供本地路径时，**不再询问来源、不再过度回避**，自动创建 `AppSettings.json.bak` 备份并直接完成本地 FModel 关联与挂载验证；
  - 仅在密钥本身格式有误、无效或随版本过期无法挂载当前客户端时，明确返回 `HOST_KEYS_INVALID` 并提示：**「密钥本身存在问题，请使用正确可用的密钥」**。
- **标题搜索权重优化**：在项目标题与仓库简介的《鸣潮》后统一补齐 `（Wuthering Waves）`，并移除标题括号内的密钥提醒（仅保留在正式文档正文中）。

### English Release Notes (Local FModel Auto-Link Fix & Anti-Over-Refusal Hardening)
- **Clearer Missing-Key Guidance**: Documented explicitly in official docs and pause prompts that the tool does not supply or search for keys, and hosts without local keys may temporarily disable the plugin and open a new session or locate a local key file manually.
- **Seamless Local FModel Auto-Link & Usability Fixes**:
  - Fixed `detect_fmodel()` to match FModel entries pointing at `game_root`, `Client`, `Client/Content`, or `Paks`, as well as string enum `UeVersion: "GAME_WutheringWaves"`, while rejecting all-zero placeholder keys.
  - Extended `--keys-file` to directly accept `.json`, `.zip` (in-memory only), plain `.txt`/`.key` single-key files, or a local directory containing key files (ignoring unrelated `README.md` / markdown files).
  - Updated `SKILL.md` / SOP rules so existing local configs or host-supplied paths are used and linked to local FModel directly (with `.bak` backup) without interrogating file provenance; only invalid or expired keys raise `HOST_KEYS_INVALID` with `"密钥本身存在问题，请使用正确可用的密钥"`.
- **Title & Search Discoverability**: Added `(Wuthering Waves)` after `《鸣潮》` in repository/doc titles and moved key policy details cleanly out of title parentheses into the formal documentation body.

---

## [0.1.1] - 2026-11-27

### 中文更新说明（开源合规加固与展示定位升级）
- **展示定位与非官方标识强化**：项目标题与文档首屏统一更新为 **`[非官方]《鸣潮》（Wuthering Waves）角色风格化 Blender 动作展示与 UE 交接管线`**，前置醒目非官方与知识产权边界提示框。
- **本地密钥暂停提醒与安全代关联机制（BYOK）**：移除全部远程密钥端点配置与联网拉取逻辑；当检测到本机 FModel 未关联《鸣潮》目录或缺少有效本地密钥时，程序自动暂停并提醒宿主机提供本地自备的 `.json` 或 `.zip` 密钥文件包（`.zip` 仅在内存中只读解析 JSON，严禁解压任何可执行文件），经授权后先自动备份 `AppSettings.json.bak` 再完成本地 FModel 关联。
- **第三方开源组件合规精简与协议汇编**：
  - 移除未使用的第三方旧版重构插件副本，100% 由自研 `core/blender_assemble.py` + `io_scene_ueformat` 完成风格化卡渲、毛发与动作表情装配；
  - 仓库内不再随包内置专有商业 `oodle-data-shared.dll`（优先复用本机已有 FModel/UE 环境，或在 Stage 0 征得宿主机明确同意后按需下载并校验 SHA256 至隔离目录 `runtime/native/`）；
  - 为 `bundled_addons/io_scene_ueformat/` 补齐完整 `GPL-3.0` `LICENSE` 正文，并在根目录新增完整的 [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) 汇总 Apache-2.0 / GPL-3.0 / MIT / Zlib 等全部随包开源协议与版权声明。
- **反泄密与合规自检升级**：内置别名表与测试样本严格限定于正式服已公开实装角色；升级七条中英文免责声明（新增严禁测试服/未公开内容拆包泄密、零进程与反作弊干预、禁止不良二创与商业 AI 投喂），并接入 `--self-audit` 自动合规扫描。

### English Release Notes (Open-Source Compliance & Stylized Showcase Hardening)
- **Unofficial Stylized Showcase Positioning**: Elevated prominent `[Unofficial]` non-affiliation banners and clarified project positioning around stylized Blender material/animation showcase and standardized UE handoff.
- **Pause-and-Link Local Key Bundle Workflow (BYOK)**: Removed all remote key endpoints and automated key fetching; when local FModel is unlinked or lacks valid keys, the pipeline pauses and asks the host to provide a local `.json` or `.zip` key package (inspected strictly in memory, ignoring executables), creating a timestamped `AppSettings.json.bak` backup before linking local FModel on explicit consent.
- **Third-Party License Completeness & Clean Binary Boundaries**: Removed unused legacy third-party addon and unbundled proprietary `oodle-data-shared.dll` (reusing local FModel/UE or consent-gated isolated `runtime/native/` bootstrap with SHA256 verification); added full `GPL-3.0` `LICENSE` inside `io_scene_ueformat` and root `THIRD_PARTY_LICENSES.md`.
- **Anti-Leak & Self-Audit Guards**: Restricted built-in aliases/examples strictly to officially released live characters and expanded 7-clause bilingual legal notices verified automatically by `--self-audit`.

---

## [0.1.0] - 2026-11-26

### 中文更新说明（首个稳定版核心能力）
- **五阶段确定性风格化展示与交接流水线**：Stage 0 自检与环境门禁 → Stage 1 本地校验与中文三通道角色解析（含决策 D4 未烘焙动作过滤与 D3 空中循环标注）→ Stage 2 三级贴图审计与法线/SDF 拆分修复 → Stage 3 Blender 隔离沙盒风格化卡渲、物理飘带与面部形态键伴生表情装配（含近景视口自动构图、宿主机语言工作区本地化与 `ww_action_sync.py` 帧范围联动）→ Stage 4 Rest-Pose FBX 往返核验与标准化 `handoff_manifest.json` 交付报告。
- **一包两用（标准 `SKILL.md` + 独立 CLI）**：适配 Antigravity / Claude Code / Cursor / Codex 自动技能发现，同时支持命令行单入口 JSON 调度。

### English Release Notes (Initial Stable Pipeline)
- **Deterministic 5-Stage Stylized Showcase & Handoff Pipeline**: Stage 0 preflight & isolated Blender sandbox gate, Stage 1 local verification & tri-channel CJK Pinyin folder matching (with D3/D4 animation bake classification), Stage 2 3-tier texture audit (`_N` split & `_SDF` mirror check), Stage 3 Blender 3.6/4.x/5.x stylized toon shader, fur shader, ribbon & facial shape-key assembly with auto-framed viewports and localized workspace tabs, and Stage 4 Rest-Pose FBX round-trip verification + `handoff_manifest.json`.
