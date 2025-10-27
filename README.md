# Web Project Build Tools

This repository contains a collection of build tools and automation scripts for a web project. These tools handle various aspects of the build process, including SEO optimization, image processing, and static page generation.

## 🛠 Tool Overview

### Build and SEO Tools

- `build-seo.js`: Master script that orchestrates all SEO-related generation tasks
- `generate-blog-data.js`: Fetches and processes blog posts from Ghost CMS
- `generate-blog-pages.js`: Creates static HTML pages for blog posts
- `generate-llms.js`: Generates LLMs.txt for AI/LLM content discovery
- `generate-robots.js`: Creates robots.txt file
- `generate-sitemap.js`: Generates XML sitemap
- `generate-static-pages.js`: Creates static HTML pages for routes
- `optimize-images.js`: Handles image optimization and conversion
- `post-build.js`: Runs post-build tasks after the main build

## ⚙️ Configuration Requirements

### Ghost CMS Configuration
```env
GHOST_URL=your-ghost-cms-url
GHOST_CONTENT_API_KEY=your-api-key
```

### Site Configuration
```env
SITE_URL=your-production-site-url
```

### FTP Deployment Configuration
```env
FTP_SERVER=your-ftp-server
FTP_USERNAME=your-ftp-username
FTP_PASSWORD=your-ftp-password
```

## 🔧 Build Process

1. Pre-build SEO tasks:
   - Generate blog data from Ghost CMS
   - Create robots.txt
   - Generate sitemap.xml
   - Create LLMs.txt

2. Main build process (Vite)

3. Post-build tasks:
   - Generate static pages
   - Generate blog pages
   - Optimize images

## 📦 Tool Details

### build-seo.js
Master script that runs all SEO-related generation tasks in the correct order. No direct configuration required.

### generate-blog-data.js
Fetches blog posts from Ghost CMS and processes featured images.
- Required config: Ghost CMS API credentials
- Output: 
  - `src/data/blog-posts.json`
  - `src/data/posts/{slug}.json`
  - `public/images/blog/{slug}.{webp,jpg}`

### generate-blog-pages.js
Creates static HTML pages for blog posts.
- Required config: Ghost CMS API credentials
- Output: Static HTML pages in `dist/blog/{slug}/index.html`

### generate-llms.js
Generates LLMs.txt for AI/LLM content discovery by extracting page metadata.
- Output: `public/llms.txt`
- Extracts from:
  - React Helmet components
  - Blog post metadata
  - Route configurations

### generate-robots.js
Creates robots.txt file with site configuration.
- Required config: `SITE_URL`
- Output: `public/robots.txt`

### generate-sitemap.js
Generates XML sitemap for search engines.
- Required config: 
  - `SITE_URL`
  - Ghost CMS API credentials (for blog posts)
- Output: `public/sitemap.xml`

### generate-static-pages.js
Creates static HTML pages for all configured routes.
- Input: Route configuration from application
- Output: Static HTML pages in `dist/{route}/index.html`

### optimize-images.js
Handles image optimization and format conversion.
- Supported formats: WebP, AVIF, JPEG, PNG
- Configuration options:
  ```js
  IMAGE_SIZES = {
    thumbnail: 400,
    medium: 800,
    large: 1200,
    xlarge: 1920,
    hero: 2400
  }
  
  IMAGE_QUALITY = {
    jpeg: 85,
    webp: 85,
    avif: 80,
    png: 90
  }
  ```

### post-build.js
Runs post-build tasks after the main build process.
- Tasks:
  - Static page generation
  - Blog page generation

## 🚀 GitHub Actions Workflow

The repository includes a GitHub Actions workflow that:
- Triggers on:
  - Push to main branch
  - Daily at 12:00 UTC
  - Manual dispatch
  - Repository dispatch events
- Builds the project
- Deploys to FTP server

Required secrets for GitHub Actions:
- `FTP_SERVER`
- `FTP_USERNAME`
- `FTP_PASSWORD`

## 📝 Prerequisites

- Node.js 20 or later
- NPM or Yarn
- Ghost CMS instance (for blog functionality)
- Sharp image processing library

## 🏃‍♂️ Running Locally

1. Install dependencies:
   ```bash
   npm install
   ```

2. Set up environment variables

3. Run the build:
   ```bash
   npm run build
   ```

## 📈 SEO Features

- Automated sitemap generation
- robots.txt creation
- Static page generation for better indexing
- Image optimization
- Blog post optimization
- AI/LLM content discovery support

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Create a new Pull Request

## 📄 License

MarketingCar.com
