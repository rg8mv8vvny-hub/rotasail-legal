# 隐私政策 / 支持页（静态站点，可直传 GitHub Pages）

文件：
- `index.html` — 英文隐私政策（App Store Connect 的 Privacy Policy URL 用这个）
- `es.html` — 西班牙语隐私政策
- `support.html` — 英/西双语支持页（Support URL 用这个）
- `README.md` — 本说明

品牌名已定稿为 **RotaSail**。页面里的品牌/仓库名（`rotasail-legal`）已由 `_tools/apply_brand.py` 替换；改品牌重跑该脚本即可。

## 发布（需要用户确认再执行，会建公开仓库）

```bash
cd "出海App/30_上架/隐私政策"
git init -b main
git add .
git commit -m "Add privacy policy and support pages"
gh repo create rotasail-legal --public --source=. --push
gh api -X POST repos/rg8mv8vvny-hub/rotasail-legal/pages -f 'source[branch]=main' -f 'source[path]=/'   # 开启 Pages
```

开启后 URL：
- 隐私政策（EN）：`https://rg8mv8vvny-hub.github.io/rotasail-legal/`
- 隐私政策（ES）：`https://rg8mv8vvny-hub.github.io/rotasail-legal/es.html`
- 支持页：`https://rg8mv8vvny-hub.github.io/rotasail-legal/support.html`

## App Store Connect 隐私营养标签

全部选 **Not Collected / 不收集**（Data Not Used to Track You）：
- Contact Info / Health & Fitness / Financial Info / Location / Sensitive Info / Contacts / User Content / Browsing History / Search History / Identifiers / Purchases / Usage Data / Diagnostics：**均不收集**。
- 照片只用于本机 Vision OCR（用户主动选择的单张图），不离开设备，不属「收集」。
- 本地通知不属数据收集；无服务器、无第三方 SDK。

## 文案里要保留的免责声明

`Estimates only — not payroll, tax, or legal advice.`（西语版：`Solo estimaciones: no es asesoría de nómina, fiscal ni legal.`）
