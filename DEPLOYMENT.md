# Deployment Guide

## Quick Start Deployment

Choose your preferred hosting platform and follow the steps below.

---

## 1. Vercel (Easiest & Recommended) ⭐

**Pros**: Automatic deployments, free tier, fast, built for React

### Step-by-Step:

1. **Push to GitHub** (if not already done)
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/portfolio.git
git push -u origin main
```

2. **Sign up on Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Click "Sign Up" and choose "GitHub"

3. **Import Project**
   - Click "Import Project"
   - Select your portfolio repository
   - Accept default settings
   - Click "Deploy"

4. **Custom Domain** (Optional)
   - In Vercel dashboard, go to Settings → Domains
   - Add your custom domain
   - Update DNS records as per Vercel's instructions

**Your site is live!** 🎉

---

## 2. Netlify

**Pros**: Easy setup, free SSL, good performance

### Option A: Connect GitHub (Automatic Deployments)

1. **Sign up at [netlify.com](https://netlify.com)**

2. **Connect GitHub**
   - Click "New site from Git"
   - Choose GitHub
   - Select your portfolio repository

3. **Configure Build**
   - Build command: `npm run build`
   - Publish directory: `build`
   - Click "Deploy"

### Option B: Drag & Drop

1. **Build your project**
```bash
npm run build
```

2. **Upload to Netlify**
   - Go to [drop.netlify.com](https://drop.netlify.com)
   - Drag and drop the `build` folder
   - Done!

---

## 3. GitHub Pages

**Pros**: Free, integrated with GitHub

### Steps:

1. **Update package.json**
```json
{
  "homepage": "https://yourusername.github.io/portfolio"
}
```

2. **Install gh-pages**
```bash
npm install --save-dev gh-pages
```

3. **Update package.json scripts**
```json
{
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build"
  }
}
```

4. **Deploy**
```bash
npm run deploy
```

5. **Enable GitHub Pages**
   - Go to repository Settings → Pages
   - Select `gh-pages` branch
   - Save

---

## 4. Firebase Hosting

**Pros**: Reliable, integrated with Google services

### Steps:

1. **Install Firebase CLI**
```bash
npm install -g firebase-tools
```

2. **Login to Firebase**
```bash
firebase login
```

3. **Initialize Firebase**
```bash
firebase init hosting
```
   - Choose your Firebase project
   - Public directory: `build`
   - Single page app: `yes`

4. **Build & Deploy**
```bash
npm run build
firebase deploy
```

---

## 5. AWS S3 + CloudFront

**Pros**: Scalable, enterprise-grade

### Steps:

1. **Build the project**
```bash
npm run build
```

2. **Create S3 bucket**
   - Go to AWS Console → S3
   - Create new bucket
   - Enable static website hosting
   - Upload `build` folder contents

3. **Set up CloudFront**
   - Create CloudFront distribution
   - Point to S3 bucket
   - Use custom domain (Route53)

---

## 6. Azure Static Web Apps

**Pros**: Microsoft integration, good performance

### Steps:

1. **Push to GitHub**

2. **Create Azure account**

3. **Create Static Web App**
   - App name: your-portfolio
   - Region: closest to you
   - Build preset: React
   - App location: `/`
   - Output location: `build`

4. **Authorize GitHub**

5. **Deploy** (automatic on push)

---

## Post-Deployment Checklist

- [ ] Custom domain configured
- [ ] SSL certificate active
- [ ] Site loads without errors
- [ ] Mobile responsive works
- [ ] Contact form functional
- [ ] Social links working
- [ ] SEO meta tags present
- [ ] Performance optimized

---

## Troubleshooting

### Issue: Blank page after deployment

**Solution**: Check build output, update homepage in package.json

### Issue: Routes not working

**Solution**: Add `_redirects` file in public folder:
```
/*  /index.html  200
```

### Issue: Styles not loading

**Solution**: Ensure CSS imports are correct, rebuild with `npm run build`

### Issue: Slow performance

**Solution**: 
- Enable gzip compression
- Optimize images
- Use CDN
- Enable caching

---

## Domain Setup (Optional)

### Using Vercel
- Add domain in Vercel dashboard
- Update DNS records

### Using Netlify
- Add domain in Netlify dashboard
- Follow DNS instructions

### Using custom domain registrar
1. Update nameservers to your hosting provider
2. Or update A/CNAME records

---

## Monitoring & Maintenance

- Set up analytics (Google Analytics)
- Monitor performance
- Check for broken links
- Keep dependencies updated

---

## Need Help?

- Vercel Docs: https://vercel.com/docs
- Netlify Docs: https://docs.netlify.com
- Firebase Docs: https://firebase.google.com/docs/hosting
- GitHub Pages: https://pages.github.com

Happy deploying! 🚀
