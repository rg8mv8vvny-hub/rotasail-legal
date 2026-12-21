# 隐私政策 / 支持页（静态站点，可直传 GitHub Pages）

文件：
- `index.html` — 英文隐私政策（App Store Connect 的 Privacy Policy URL 用这个）
- `es.html` — 西班牙语隐私政策
- `support.html` — 英/西双语支持页（Support URL 用这个）
- `README.md` — 本说明

品牌名已定稿为 **RotaSail**。页面里的品牌/仓库名（`rotasail-legal`）已由 `_tools/apply_brand.py` 替换；改品牌重跑该脚本即可。

## 发布状态：✅ 已上线（2026-12-21，用户确认后推的）

- 仓库：`https://github.com/rg8mv8vvny-hub/rotasail-legal`（公开）· Pages 已开（legacy build，main /）
- 隐私政策（EN）：`https://rg8mv8vvny-hub.github.io/rotasail-legal/`（**已填进 ASO 文案**）
- 隐私政策（ES）：`https://rg8mv8vvny-hub.github.io/rotasail-legal/es.html`
- 支持页：`https://rg8mv8vvny-hub.github.io/rotasail-legal/support.html`（**已填进 ASO 文案**）

> 避坑：本机全局 git 配了 `url.https://gh-proxy.com/https://github.com/.insteadof https://github.com/`，且 github.com 直连不通 → `git push` 会失败（gh-proxy 不接受带凭据的 push）。
> 本次是用 **GitHub Contents API**（`PUT /repos/<owner>/<repo>/contents/<path>`，base64 内容）逐个文件写上去的；本地 git 用 `git fetch https://gh-proxy.com/https://github.com/rg8mv8vvny-hub/rotasail-legal.git main` 对齐了远端。
> 以后改页面：直接改本地 3 个 HTML / README → 再用 Contents API PUT 同名文件（带 `sha`）→ Pages 约 1 分钟自动重建。

## App Store Connect 隐私营养标签

全部选 **Not Collected / 不收集**（Data Not Used to Track You）：
- Contact Info / Health & Fitness / Financial Info / Location / Sensitive Info / Contacts / User Content / Browsing History / Search History / Identifiers / Purchases / Usage Data / Diagnostics：**均不收集**。
- 照片只用于本机 Vision OCR（用户主动选择的单张图），不离开设备，不属「收集」。
- 本地通知不属数据收集；无服务器、无第三方 SDK。

## 文案里要保留的免责声明

`Estimates only — not payroll, tax, or legal advice.`（西语版：`Solo estimaciones: no es asesoría de nómina, fiscal ni legal.`）
