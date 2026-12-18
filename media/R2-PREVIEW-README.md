# Rooftop Relay · R2 RC1 Gate 1 低清预览（仅供审核）

**PREVIEW ONLY — NOT FINAL RENDER EVIDENCE — NOT PASSED — RIGHTS OPEN.**

本目录来自只读 WIP `deliverables/01_project/rooftop_relay_r2_rc1.blend`（40,687,525 B，SHA-256 `9db8cafc3a1f10838197a322038ee0ae8ff39329eb4b36208646c30aa9d4ded9`）。RC1 是供独立 Art / Verifier 终审与 R3 对照的候选工程，不是商业终版。Lead 已转达独立 Verifier 对该 RC1(v20) 的硬几何 FAIL：鞋、板、轮组与屋面闭合体积仍有真实穿入；本构建者未改 RC1 或洗白结论。

## 内容

- `stills/`：36 张真实 EEVEE 低清代理 PNG，640×360 RGB8，每张<1 MB（241,998–313,520 B，总10,084,302 B）。每镜9张覆盖首/中/尾/腾空峰值/关键接触，逐张字节与SHA见 `artifacts/r2/preview_manifest.json`。全部 Pillow 从像素新缓冲重编码，去掉raw本机路径等文本元数据。
- `contact_sheets/`：4张3×3预览联系表，1412×996，由本目录九张代理静帧缩排；仅为Gate1导航，不是验收或终渲证据。为控制<1 MB回退索引P8，只保留必需PLTE，无文本元数据。Gate2最终联系表须从1920×1080终渲帧重做且输出不低于1920×1080。
- `rooftop_relay_r2_gate1_animatic_480x270_24fps.mp4`：完整30.000 s低清animatic，480×270、24/1 fps、实际720帧，H.264 High yuv420p，4,829,373 B，SHA-256 `ab8fc7f6d2022ae0c0b16a40a8f0b084b21ff9b596f5615d1c65c6ca3ebbb59d`。无音轨（可选声音跳过）；无外部素材。由分片shared-slot低清渲染720帧，再解码像素编码，raw已整目录删除。

## 审核指引与限制

- 静帧、联系表、成片皆为 Gate1 低清，非1080p终渲，不用于最终发行/商业交付。
- 艺术观感属独立 Art 评审：暖金夕照、角色分色、银蓝金属风道相对较早版本有改善，但共握窗口棒身/红环仍可能被手袖遮挡，个别远景角色小，表情/环境生命感/城市层次未达最终质量。不要以本预览单独宣称通过。
- 技术状态以独立Verifier全720真实变形网格/闭固体证据为准；R2-C报告 `artifacts/r2/R2-C-REPORT.md` 明列生产者稀疏27帧结果、raw未清零项、构建/渲染实测哈希、工具事故与R3方案。
- 权利/合同 OPEN，不是已清权。R0/R1 证据不被本目录替换。
