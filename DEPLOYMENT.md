# Deployment Guide

Complete guide for deploying the Electronic Shop Billing System to production.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Deployment Options](#deployment-options)
3. [Vercel Deployment](#vercel-deployment)
4. [Netlify Deployment](#netlify-deployment)
5. [Environment Configuration](#environment-configuration)
6. [Database Setup](#database-setup)
7. [Post-Deployment](#post-deployment)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before deploying, ensure you have:
- A GitHub account (for repository hosting)
- A Supabase project (for database)
- Node.js 16+ installed locally
- Git installed and configured

---

## Deployment Options

This application can be deployed to various platforms:

### Recommended Platforms
1. **Vercel** - Best for Next.js/React apps, free tier available
2. **Netlify** - Great for static sites, easy deployment
3. **AWS Amplify** - Full-featured, AWS ecosystem
4. **GitHub Pages** - Free, but limited features
5. **Self-hosted** - Full control, requires server setup

---

## Vercel Deployment

### Step 1: Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin <your-github-repo-url>
git push -u origin main
```

### Step 2: Import to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Sign in with GitHub
3. Click "New Project"
4. Import your repository
5. Configure project:
   - **Framework Preset**: Vite
   - **Root Directory**: ./
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`

### Step 3: Add Environment Variables

In Vercel project settings, add:

```
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Step 4: Deploy

Click "Deploy" and wait for build to complete.

### Step 5: Custom Domain (Optional)

1. Go to Project Settings > Domains
2. Add your custom domain
3. Update DNS records as instructed

---

## Netlify Deployment

### Step 1: Build Configuration

Create `netlify.toml` in project root:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Step 2: Deploy via Netlify CLI

```bash
npm install -g netlify-cli
netlify login
netlify init
netlify deploy --prod
```

### Step 3: Add Environment Variables

```bash
netlify env:set VITE_SUPABASE_URL "your_supabase_url"
netlify env:set VITE_SUPABASE_ANON_KEY "your_supabase_anon_key"
```

Or via Netlify UI:
1. Go to Site Settings > Environment Variables
2. Add your variables

---

## AWS Amplify Deployment

### Step 1: Install Amplify CLI

```bash
npm install -g @aws-amplify/cli
amplify configure
```

### Step 2: Initialize Amplify

```bash
amplify init
```

### Step 3: Configure Build Settings

Create `amplify.yml`:

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - npm install
    build:
      commands:
        - npm run build
  artifacts:
    baseDirectory: dist
    files:
      - '**/*'
  cache:
    paths:
      - node_modules/**/*
```

### Step 4: Deploy

```bash
amplify publish
```

---

## Self-Hosted Deployment

### Using Docker

Create `Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

RUN npm install -g serve

EXPOSE 3000

CMD ["serve", "-s", "dist", "-l", "3000"]
```

Create `docker-compose.yml`:

```yaml
version: '3.8'
services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - VITE_SUPABASE_URL=${VITE_SUPABASE_URL}
      - VITE_SUPABASE_ANON_KEY=${VITE_SUPABASE_ANON_KEY}
    restart: unless-stopped
```

Build and run:

```bash
docker-compose up -d
```

### Using Nginx

1. Build the project:
```bash
npm run build
```

2. Copy `dist` folder to server:
```bash
scp -r dist/* user@server:/var/www/html/
```

3. Configure Nginx (`/etc/nginx/sites-available/electroshop`):

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass https://your-supabase-url.supabase.co;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
}
```

4. Enable site and restart Nginx:
```bash
sudo ln -s /etc/nginx/sites-available/electroshop /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## Environment Configuration

### Production Environment Variables

Create `.env.production`:

```env
VITE_SUPABASE_URL=https://xxxxx.supabase.co
VITE_SUPABASE_ANON_KEY=your_production_anon_key
```

### Security Best Practices

1. **Never commit `.env` files** to version control
2. **Use environment-specific keys** for dev/staging/prod
3. **Rotate keys regularly**
4. **Use Row Level Security** in Supabase
5. **Enable HTTPS only** in production
6. **Set up CORS properly** in Supabase

---

## Database Setup

### Supabase Production Configuration

1. **Enable Connection Pooling**
   - Go to Project Settings > Database
   - Enable connection pooling for better performance

2. **Configure Backups**
   - Supabase Pro: Daily automated backups
   - Free tier: Manual backups via SQL exports

3. **Set Up Monitoring**
   - Enable Supabase monitoring
   - Set up alerts for high usage

4. **Optimize Indexes**
   ```sql
   -- Already created in migration, verify:
   ANALYZE products;
   ANALYZE invoices;
   ANALYZE invoice_items;
   ```

5. **Review RLS Policies**
   - Test all policies thoroughly
   - Ensure no data leaks

---

## Post-Deployment

### Initial Setup

1. **Create Admin User**
   ```sql
   -- Via Supabase SQL Editor
   INSERT INTO profiles (id, email, full_name, role, is_active)
   VALUES (
     'user_id_from_auth',
     'admin@yourcompany.com',
     'System Admin',
     'admin',
     true
   );
   ```

2. **Load Initial Data**
   - Run `sample-data.sql` script
   - Customize for your business

3. **Test All Features**
   - Create test invoice
   - Verify PDF generation
   - Test all CRUD operations
   - Check permissions

### Monitoring

1. **Set Up Analytics**
   - Google Analytics
   - Vercel Analytics
   - Supabase Analytics

2. **Error Tracking**
   - Sentry
   - LogRocket
   - Rollbar

3. **Performance Monitoring**
   - Lighthouse CI
   - Web Vitals
   - Supabase Performance Insights

### Backup Strategy

1. **Database Backups**
   ```bash
   # Automated daily backups in Supabase Pro
   # For free tier, export manually:
   pg_dump -h db.xxxxx.supabase.co -U postgres -d postgres > backup.sql
   ```

2. **Code Backups**
   - Keep GitHub repository up-to-date
   - Tag releases: `git tag -a v1.0.0 -m "Production release"`

---

## SSL/HTTPS Configuration

### Let's Encrypt (Nginx)

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
sudo certbot renew --dry-run
```

### Cloudflare (Recommended)

1. Add domain to Cloudflare
2. Update nameservers
3. Enable SSL/TLS (Full mode)
4. Enable "Always Use HTTPS"
5. Enable "Automatic HTTPS Rewrites"

---

## Performance Optimization

### Build Optimization

```bash
# Analyze bundle size
npm run build -- --report

# Optimize images (if any added later)
npm install -D vite-plugin-imagemin
```

### CDN Configuration

1. **Vercel**: Automatic global CDN
2. **Netlify**: Automatic CDN
3. **Self-hosted**: Use Cloudflare CDN

### Caching Strategy

Configure in `vercel.json` or `netlify.toml`:

```json
{
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

---

## Scaling Considerations

### Database Scaling

1. **Supabase Pro**: Auto-scaling
2. **Connection Pooling**: Enable in Supabase
3. **Read Replicas**: For high read loads
4. **Indexes**: Ensure all queries are optimized

### Application Scaling

1. **Vercel/Netlify**: Automatic scaling
2. **Self-hosted**: Use load balancer (Nginx, HAProxy)
3. **Horizontal scaling**: Multiple instances behind LB

---

## Troubleshooting

### Build Failures

**Error**: "Module not found"
```bash
# Solution: Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

**Error**: "Out of memory"
```bash
# Solution: Increase Node memory
NODE_OPTIONS="--max-old-space-size=4096" npm run build
```

### Runtime Issues

**Error**: "Failed to fetch"
- Check CORS settings in Supabase
- Verify environment variables
- Check network connectivity

**Error**: "Permission denied"
- Review RLS policies
- Verify user authentication
- Check admin role assignment

### Database Issues

**Error**: "Too many connections"
- Enable connection pooling
- Review connection usage
- Increase connection limits (Supabase Pro)

**Error**: "Query timeout"
- Add indexes to slow queries
- Optimize query structure
- Consider read replicas

---

## Rollback Procedure

### Application Rollback

**Vercel/Netlify**:
1. Go to Deployments
2. Find previous working version
3. Click "Promote to Production"

**Self-hosted**:
```bash
git checkout <previous-version-tag>
npm install
npm run build
# Deploy dist folder
```

### Database Rollback

```bash
# Restore from backup
psql -h db.xxxxx.supabase.co -U postgres -d postgres < backup.sql
```

---

## Maintenance Mode

Create `maintenance.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Maintenance</title>
    <style>
        body {
            font-family: Arial;
            text-align: center;
            padding: 50px;
        }
    </style>
</head>
<body>
    <h1>System Maintenance</h1>
    <p>We'll be back shortly!</p>
</body>
</html>
```

Enable in Nginx:
```nginx
location / {
    return 503;
    error_page 503 /maintenance.html;
}
```

---

## Security Checklist

- [ ] HTTPS enabled
- [ ] Environment variables secured
- [ ] RLS policies tested
- [ ] Admin passwords strong
- [ ] Backup system configured
- [ ] Error tracking enabled
- [ ] Monitoring set up
- [ ] API rate limiting (via Supabase)
- [ ] CORS properly configured
- [ ] SQL injection prevention (via Supabase)
- [ ] XSS prevention (React default)

---

## Support

For deployment issues:
1. Check Vercel/Netlify logs
2. Check browser console
3. Review Supabase logs
4. Check this documentation
5. Contact platform support

---

## Additional Resources

- [Vite Deployment](https://vitejs.dev/guide/static-deploy.html)
- [Supabase Documentation](https://supabase.com/docs)
- [Vercel Documentation](https://vercel.com/docs)
- [Netlify Documentation](https://docs.netlify.com)
