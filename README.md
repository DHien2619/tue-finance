# Tuệ Finance — Personal Finance PWA

Progressive Web App quản lý tài chính cá nhân: dòng tiền, đầu tư, chứng khoán, bất động sản.

**Tác giả:** Lê Đình Chánh Tuệ (PhD) — CEO AIECOS

## Stack

- Single-file HTML + manifest + service-worker (offline-first PWA)
- Tailwind CSS via CDN, Chart.js, Lucide icons
- Lưu cục bộ bằng localStorage — không backend, không tài khoản

## Deploy lên Vercel

### Cách nhanh nhất — Drag & Drop (30 giây)
1. Vào https://vercel.com/new
2. Kéo cả folder này (hoặc file `tue-finance-deploy.zip`) thả vào
3. Vercel tự detect static site, deploy ngay

### Cách auto-deploy — GitHub
1. Tạo repo trống tại https://github.com/new (đừng tick README)
2. Push code từ folder này lên repo
3. Tại https://vercel.com/new → Import repo → Deploy

## Cấu trúc
- `index.html` — app chính
- `manifest.webmanifest` — PWA manifest (installable)
- `service-worker.js` — offline cache
- `vercel.json` — cache headers + security headers

## Cài lên điện thoại sau khi deploy
- **iPhone (Safari):** mở URL Vercel → Share → Add to Home Screen
- **Android (Chrome):** mở URL → menu ⋮ → Install app
