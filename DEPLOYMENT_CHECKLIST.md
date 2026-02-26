# 🚀 Sinar Tani - Deployment Checklist

## ✅ Pre-Deployment Setup

### 1. GitHub Repository
- [x] Code pushed to: `https://github.com/kakaloviech/sinar-tani`
- [x] `.env.example` file added
- [x] `vercel.json` configured

### 2. Vercel Account Setup
- [ ] Login to Vercel: https://vercel.com/login
- [ ] Import project from GitHub: `kakaloviech/sinar-tani`
- [ ] Project name: `sinar-tani` (or your preferred name)

---

## 🔐 Environment Variables (REQUIRED)

Set these in **Vercel Dashboard → Settings → Environment Variables**:

| Variable | Value | Environment |
|----------|-------|-------------|
| `MONGODB_URI` | `mongodb+srv://<username>:<password>@<cluster>.mongodb.net/sinar_tani` | Production, Preview, Development |
| `JWT_SECRET` | `sinar_tani_secret_key_2026_kakaloviech_production_secure` | Production, Preview, Development |
| `NODE_ENV` | `production` | Production |

### How to Get MongoDB URI:

1. Go to: https://cloud.mongodb.com
2. Login/Register (free tier available)
3. Create a new cluster (M0 Free tier)
4. Click **Connect** → **Connect your application**
5. Copy connection string
6. Replace `<password>` with your database password
7. Replace `<dbname>` with `sinar_tani`

**Example:**
```
mongodb+srv://myuser:MyPassword123@cluster0.abc123.mongodb.net/sinar_tani
```

---

## 🌐 MongoDB Atlas Network Access

**IMPORTANT:** Allow Vercel to connect to your database

1. Go to MongoDB Atlas → **Network Access**
2. Click **Add IP Address**
3. Select **Allow Access from Anywhere** (0.0.0.0/0)
4. Click **Confirm**

⚠️ **Security Note:** This is safe for development. For production, whitelist Vercel's IP ranges.

---

## 📦 Deploy to Vercel

### Option 1: Via Vercel Dashboard (Recommended)

1. Go to: https://vercel.com/new
2. Click **Import Git Repository**
3. Select GitHub account: `kakaloviech`
4. Find repository: `sinar-tani`
5. Click **Import**
6. Configure:
   - **Project Name:** `sinar-tani`
   - **Framework Preset:** Other
   - **Root Directory:** `./` (default)
   - **Build Command:** (leave empty)
   - **Output Directory:** (leave empty)
   - **Install Command:** `npm install`
7. Click **Environment Variables** and add all required vars (see above)
8. Click **Deploy**

### Option 2: Via Vercel CLI

```bash
# Install Vercel CLI globally
npm i -g vercel

# Login to Vercel
vercel login

# Navigate to project folder
cd C:\Users\Kaka\Downloads\sinar-tani-mongo

# Deploy
vercel

# Deploy to production
vercel --prod
```

---

## ✅ Post-Deployment Verification

### 1. Check Deployment Status
- Go to: https://vercel.com/dashboard
- Click on your project
- Check **Deployments** tab
- Status should be: **Ready**

### 2. Test Application Features

Open your Vercel URL (e.g., `https://sinar-tani.vercel.app`) and test:

- [ ] **Homepage** loads correctly
- [ ] **Login** page works
- [ ] **Register** new user
- [ ] **Dashboard** accessible after login
- [ ] **Kalkulator Tani** functional
- [ ] **Pasar Tani** (Marketplace) loads
- [ ] **Radar Hama** (Pest Map) displays
- [ ] **Monitor Harga** (Price Monitor) shows data
- [ ] **Admin Panel** accessible (if admin user exists)

### 3. Check Function Logs

1. Vercel Dashboard → Project → **Functions**
2. Click on function name
3. Check **Logs** tab
4. Look for errors

**Expected log messages:**
```
[MongoDB] Terhubung ke: mongodb+srv://***@cluster.mongodb.net/sinar_tani
✅ Success - Function executed successfully
```

---

## 🐛 Troubleshooting

### Error: FUNCTION_INVOCATION_FAILED

**Cause:** MongoDB connection issue

**Solution:**
1. Check `MONGODB_URI` in Vercel Environment Variables
2. Verify MongoDB Atlas credentials
3. Check Network Access (0.0.0.0/0)
4. Review Vercel Function Logs

---

### Error: 500 Internal Server Error

**Cause:** Missing dependencies or configuration

**Solution:**
1. Check all dependencies in `package.json`
2. Run `npm install` locally
3. Push `package-lock.json` to GitHub
4. Redeploy in Vercel

---

### Error: JWT Token Invalid

**Cause:** JWT_SECRET not set or changed

**Solution:**
1. Set `JWT_SECRET` in Vercel Environment Variables
2. Use a strong, random secret (32+ characters)
3. Redeploy

---

### Error: MongoDB Connection Timeout

**Cause:** Network access blocked

**Solution:**
1. MongoDB Atlas → Network Access
2. Add IP: `0.0.0.0/0`
3. Save and wait 1-2 minutes
4. Retry

---

## 🔄 Update Deployment

### Automatic Deployment (Recommended)

Vercel will auto-deploy when you push to GitHub:

```bash
# Make changes
git add .
git commit -m "Your changes"
git push origin main

# Vercel will automatically deploy
```

### Manual Redeploy

1. Vercel Dashboard → Project → **Deployments**
2. Click **⋮** (three dots) on latest deployment
3. Click **Redeploy**

---

## 📊 Monitoring & Analytics

### Vercel Analytics
1. Vercel Dashboard → Project → **Analytics**
2. Enable **Web Analytics** (free)
3. View traffic, performance, errors

### Function Metrics
1. Vercel Dashboard → Project → **Functions**
2. View:
   - Invocation count
   - Error rate
   - Duration (p50, p95, p99)

---

## 🔒 Security Best Practices

### 1. Environment Variables
- ✅ Never commit `.env` file
- ✅ Use Vercel Environment Variables
- ✅ Rotate secrets periodically

### 2. Database
- ✅ Use strong passwords
- ✅ Enable MongoDB Atlas backup
- ✅ Monitor database access logs

### 3. Authentication
- ✅ Use strong JWT_SECRET (32+ chars)
- ✅ Set token expiration (7 days default)
- ✅ Implement rate limiting (already configured)

---

## 📞 Support & Resources

- **Vercel Docs:** https://vercel.com/docs
- **MongoDB Atlas:** https://www.mongodb.com/docs/atlas/
- **Vercel Community:** https://github.com/vercel/vercel/discussions
- **Project Repo:** https://github.com/kakaloviech/sinar-tani

---

## 🎯 Quick Links

| Service | URL |
|---------|-----|
| Vercel Dashboard | https://vercel.com/dashboard |
| MongoDB Atlas | https://cloud.mongodb.com |
| GitHub Repo | https://github.com/kakaloviech/sinar-tani |
| Vercel Logs | https://vercel.com/[project]/functions |

---

**Last Updated:** 2026-02-26  
**Version:** 2.0.0  
**Status:** Ready for Deployment ✅
