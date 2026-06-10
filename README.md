# ТУРВОЯЖ — Аренда премиум авто и яхт в Сочи

Сайт премиального проката автомобилей и яхт в Сочи.

## GitHub'ga yuklash va Vercel'da joylash

### 1. GitHub'ga yuklash

1. [GitHub](https://github.com) ga kiring va yangi repository yarating (masalan: `tour-voyazh`)
2. Lokal fayllarni GitHub'ga yuklang:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/SIZING_USERNAME/tour-voyazh.git
git push -u origin main
```

### 2. Vercel'da joylash

1. [Vercel](https://vercel.com) ga kiring va "Add New Project" ni bosing
2. GitHub'dan `tour-voyazh` repository'sini tanlang
3. Framework: "Other" ni tanlang
4. Root directory: `./` ni qoldiring
5. "Deploy" ni bosing

## Tuzilma

- `index.html` — Asosiy HTML fayl
- `assets/` — JS va CSS fayllar
- `hero-bmw-sochi.jpg` — Hero rasm
- `favicon.ico` — Favicon
- `vercel.json` — Vercel konfiguratsiyasi (SPA routing uchun)

## Eslatmalar

- Sayt React SPA (Single Page Application) sifatida ishlaydi
- Barcha rasmlar original saytdan (by76zkmqjt76w.kimi.page) yuklanadi
- Client-side routing ishlashi uchun `vercel.json` fayli talab qilinadi
