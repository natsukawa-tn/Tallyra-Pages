# Tallyra-Pages

Tallyra 的产品页与隐私政策（GitHub Pages）。结构与 Zairyu-Pages / Reki-Pages 相同。

- `index.html`：按浏览器语言跳转到 `ja/`、`en/`、`ko/`、`zh-Hans/`、`zh-Hant/`（默认 `en/`，与 App 内隐私政策链接的语言规则一致）
- `<lang>/index.html`：产品介绍
- `<lang>/privacy.html`：隐私政策（App 内「我的 › 隐私政策」与付费页链接到这里）
- `styles.css`：样式；`assets/`：App 图标

App 中的地址：`AppConstants.pagesBaseURL = https://natsukawa-tn.github.io/Tallyra-Pages`

App Store：`https://apps.apple.com/app/id6819043244`（各语言 `index.html` 的下载按钮）。
App 的功能或数据处理方式变化时，同步更新 5 种语言的隐私政策和「最后更新」日期。
