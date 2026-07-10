# 🧶 CroSlay — Handmade Crochet Business Website

A static website with a serverless contact form, built for a small
handmade crochet business and deployed on **AWS** as a hands-on cloud
engineering project.

🔗 **Live site:** https://d11xgs9gww2i05.cloudfront.net

---

## 📖 About This Project

CroSlay is a real business website for a handmade crochet shop, built and
deployed end-to-end on AWS. What started as a static site hosted on S3 +
CloudFront was later extended with a fully serverless contact form —
turning it into a small full-stack project covering both frontend hosting
and backend infrastructure.

## 🛠️ Tech Stack

**Frontend**
- HTML5, CSS3 (no frameworks — hand-written, responsive design)
- Vanilla JavaScript (Fetch API for form submission)
- Google Fonts (Fraunces, Karla)

**Cloud Infrastructure (AWS)**
- **Amazon S3** — static website hosting (storage + web server)
- **Amazon CloudFront** — CDN for global content delivery, caching, and
  HTTPS/SSL
- **Amazon API Gateway** — REST API endpoint for the contact form
- **AWS Lambda** — serverless function handling form submissions (Python)
- **Amazon DynamoDB** — NoSQL database storing contact form submissions

## ☁️ Architecture

**Static site delivery:**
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

**Contact form (serverless backend):**
```
User fills form (index.html)
      │
      ▼
API Gateway  (POST /contact)
      │
      ▼
Lambda  (croslay-contact-handler)
      │
      ▼
DynamoDB  (croslay-contact-submissions)
```

**How it works:**
1. Static files (`index.html`, `style.css`, images) are stored in an S3
   bucket configured for static website hosting.
2. A CloudFront distribution sits in front of the S3 bucket, caching
   content at edge locations worldwide for faster load times and serving
   the site over HTTPS.
3. The contact form on the page sends a POST request (via `fetch`) to an
   API Gateway endpoint.
4. API Gateway triggers a Lambda function, which validates the input and
   writes the submission to a DynamoDB table.
5. The frontend shows a success or error message based on the API
   response, without the page reloading.

## ✨ Features

- Fully responsive layout (mobile, tablet, desktop)
- Custom "chain-stitch" divider — a CSS-drawn design detail inspired by
  the craft itself
- Product gallery grid
- Direct WhatsApp and Instagram ordering links
- Serverless contact form with real-time submit feedback
- Globally cached delivery via CloudFront, served over HTTPS

## 🚀 Deployment Steps

**Static hosting**
1. Created an S3 bucket with static website hosting enabled
   (`index.html` as the index document)
2. Configured a bucket policy for public read access
3. Uploaded site files (`index.html`, `style.css`, `images/`)
4. Created a CloudFront distribution with the S3 website endpoint as the
   origin
5. Set the CloudFront default root object to `index.html`

**Serverless contact form**
6. Created a DynamoDB table (`croslay-contact-submissions`) with
   `submissionId` as the partition key
7. Wrote a Python Lambda function to validate form input and write items
   to DynamoDB
8. Attached a DynamoDB access policy to the Lambda execution role
9. Created a REST API in API Gateway with a `/contact` resource and POST
   method, integrated with the Lambda function, with CORS enabled
10. Deployed the API to a `prod` stage and connected the frontend form to
    the resulting endpoint
11. Invalidated the CloudFront cache after each deployment to serve
    updated files

## 📈 What I Learned

- Difference between an S3 **REST endpoint** and a **website endpoint**,
  and why it matters for CloudFront origin configuration
- How S3 bucket policies and "Block Public Access" settings interact
- Why CloudFront is needed for HTTPS when S3 static hosting only serves
  HTTP
- Debugging real deployment errors (e.g. 504 Gateway Timeout caused by an
  origin protocol mismatch, and a missing default root object)
- How to wire together API Gateway, Lambda, and DynamoDB into a working
  serverless backend
- Why IAM roles need explicit permissions before a Lambda function can
  access another AWS service
- That CloudFront caches aggressively — updated S3 files won't appear
  live until a cache invalidation is run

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
- [ ] Email notification on new submission (SES)
- [ ] Simple admin view to read submissions without opening the AWS
      console

---

Built as part of an AWS cloud engineering learning project.