# 🧶 CroSlay — Handmade Crochet Business Website

A static website built for a small handmade crochet business, deployed on
**AWS** as a hands-on cloud engineering project.

🔗 **Live site:** https://d11xgs9gww2i05.cloudfront.net

---

## 📖 About This Project

CroSlay is a real business website for a handmade crochet shop, built and
deployed end-to-end on AWS. Beyond the frontend, this project was primarily
a practical exercise in cloud infrastructure — going from a local HTML/CSS
file to a globally distributed, HTTPS-secured website using core AWS
services.

## 🛠️ Tech Stack

**Frontend**
- HTML5, CSS3 (no frameworks — hand-written, responsive design)
- Google Fonts (Fraunces, Karla)

**Cloud Infrastructure (AWS)**
- **Amazon S3** — static website hosting (storage + web server)
- **Amazon CloudFront** — CDN for global content delivery, caching, and
  HTTPS/SSL

## ☁️ Architecture

```
User Browser
      │
      ▼
CloudFront (CDN + HTTPS)
      │
      ▼
S3 Bucket (Static Website Hosting)
      │
      ▼
 index.html / style.css / images/
```

**How it works:**
1. Static files (`index.html`, `style.css`, images) are stored in an S3
   bucket configured for static website hosting.
2. A CloudFront distribution sits in front of the S3 bucket, caching
   content at edge locations worldwide for faster load times.
3. CloudFront terminates HTTPS, so visitors get a secure connection even
   though the S3 origin only serves HTTP.

## ✨ Features

- Fully responsive layout (mobile, tablet, desktop)
- Custom "chain-stitch" divider — a CSS-drawn design detail inspired by
  the craft itself
- Product gallery grid
- Direct WhatsApp and Instagram ordering links
- Globally cached delivery via CloudFront, served over HTTPS

## 🚀 Deployment Steps

1. Created an S3 bucket with static website hosting enabled
   (`index.html` as the index document)
2. Configured a bucket policy for public read access
3. Uploaded site files (`index.html`, `style.css`, `images/`)
4. Created a CloudFront distribution with the S3 website endpoint as the
   origin
5. Set the CloudFront default root object to `index.html`
6. Verified the site loads over HTTPS via the CloudFront domain

## 📈 What I Learned

- Difference between an S3 **REST endpoint** and a **website endpoint**,
  and why it matters for CloudFront origin configuration
- How S3 bucket policies and "Block Public Access" settings interact
- Why CloudFront is needed for HTTPS when S3 static hosting only serves
  HTTP
- Debugging real deployment errors (e.g. 504 Gateway Timeout caused by an
  origin protocol mismatch, and a missing default root object)

## 🗂️ Project Structure

```
croslay-website/
├── index.html
├── style.css
├── images/
└── README.md
```

## 🔜 Future Improvements

- [ ] Add real product photography
- [ ] Custom domain via Route 53 + ACM
- [ ] CI/CD pipeline for automatic deployment on push
- [ ] Contact form backend (Lambda + API Gateway)

---

Built as part of an AWS cloud engineering learning project.
