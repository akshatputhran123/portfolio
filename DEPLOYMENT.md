# Deployment Guide for Portfolio Website

## Quick Deploy to Vercel

### Method 1: Using Vercel CLI (Fastest)

1. **Login to Vercel:**
   ```bash
   vercel login
   ```
   - This will open a browser window for authentication
   - Follow the prompts to authenticate

2. **Deploy to Production:**
   ```bash
   vercel --prod
   ```
   - Answer the prompts:
     - Set up and deploy? **Yes**
     - Which scope? (Select your account)
     - Link to existing project? **No**
     - Project name? (Press Enter for default: `portfolio`)
     - Directory? (Press Enter for current directory: `./`)
     - Override settings? **No**

3. **Your site will be deployed and you'll get a URL like:**
   ```
   https://portfolio-xxxxx.vercel.app
   ```

### Method 2: Using Vercel Dashboard

1. Go to [https://vercel.com](https://vercel.com) and sign in
2. Click **"Add New Project"**
3. If your code is in Git:
   - Import your Git repository
   - Vercel will auto-detect settings
   - Click **"Deploy"**
4. If your code is local:
   - Install Vercel CLI: `npm install -g vercel`
   - Run `vercel` in your project directory
   - Follow the prompts

### After Deployment

- Your site will be live at: `https://your-project-name.vercel.app`
- You can add a custom domain in Vercel dashboard
- Every push to your main branch will auto-deploy (if connected to Git)

## Local Testing

To test locally before deploying:
```bash
python -m http.server 8000
```
Then visit: http://localhost:8000

