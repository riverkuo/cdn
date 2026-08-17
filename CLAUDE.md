# cdn 開發紀錄與規則

## 大綱

- 此專案為我自己為了練習 CDN 所用，此專案會分成五階段，循序使用不同的 CDN 方式。

```Markdown
    Amplify → App Runner → EC2 → ECS → OpenNext
```

## 架構與使用服務

CSP: `AWS`
CI/CD: `GitHub Actions`
CDN: `Cloudflare`

- Server-side 框架：`Next.js`

- Domain name: `riverdevv.com` (GoDaddy)

## 需要考慮

- Server 管理：
  - OOM 時策略
  - process 管理
  - reverse proxy

## repo 管理方式

- 使用分為五個分支，分別套用不同的 CDN 設定： Amplify、App Runner、EC2、ECS、OpenNext
- master branch 應該已經包含了用 `Next` 製作的網站內容，branch 涵蓋的是 各種 CDN 方法的不同設定
