# ResQBox Food – Website

A modern, fully responsive website for [ResQBox Food](https://resqboxfood.com.au) — Australia's food rescue platform.

## 🌐 Live Site
Both of these should resolve to the same page:
- https://resqboxfood.com
- https://www.resqboxfood.com

## 🛠 Tech Stack
- Pure HTML, CSS, and vanilla JavaScript (no frameworks needed)
- Hosted on GitHub Pages
- Custom domain via GoDaddy DNS

---

## 🚀 Deployment Guide

### Step 1 — Upload to GitHub
1. Create a new GitHub repository named **exactly**: `resqboxfood.github.io` (or any name if using custom domain)
2. Upload `index.html` as the only file in the root

### Step 2 — Enable GitHub Pages
1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select `main` branch → `/ (root)`
3. Click **Save**
4. GitHub will give you a URL like `https://yourusername.github.io/reponame`

### Step 3 — Add Custom Domain in GitHub
1. Still in **Settings → Pages**, type `resqboxfood.com` in the **Custom domain** field
2. Click Save → GitHub will verify and issue an SSL certificate (may take 10–30 mins)

### Step 4 — Fix DNS in GoDaddy
Log into GoDaddy DNS Manager and add/update these records:

| Type  | Name | Value                   | TTL  |
|-------|------|-------------------------|------|
| A     | @    | 185.199.108.153         | 600  |
| A     | @    | 185.199.109.153         | 600  |
| A     | @    | 185.199.110.153         | 600  |
| A     | @    | 185.199.111.153         | 600  |
| CNAME | www  | yourusername.github.io  | 600  |

> Replace `yourusername` with your actual GitHub username.

### Step 5 — Wait & Verify
- DNS changes can take 5 minutes to 48 hours to propagate
- Once done, both `resqboxfood.com` and `www.resqboxfood.com` will show the same site
- GitHub Pages automatically handles HTTPS (free SSL)

---

## 📱 Responsive
The site is fully responsive for:
- 📱 Mobile (320px+)
- 📟 Tablet (768px+)
- 💻 Desktop (1024px+)
- 🖥 Large screen (1440px+)

## 🔗 App Links Included
- Customer App – App Store & Google Play
- Kitchen (Restaurant) App – App Store & Google Play

---

*Built with ❤️ for ResQBox Food — Save Food. Save Money. Save Community.*
