# 🚀 Deploy EduHub to Live Servers

## Quick Deploy Instructions

Your project is ready! Follow these steps to deploy:

### Option A: Deploy to Render.com (Easiest - Free)

#### 1. Create GitHub Repository
1. Go to https://github.com/new
2. Name it "eduhub-project"
3. Click "Create repository"
4. Run these commands:

```bash
cd /Users/deepakspc/Downloads/EduHub-SIH-main
git remote add origin https://github.com/YOUR_USERNAME/eduhub-project.git
git push -u origin main
```

#### 2. Deploy Backend on Render
1. Go to https://render.com (sign up free)
2. Click "New +" → "Web Service"
3. Connect your GitHub repo
4. Configure:
   - **Name**: eduhub-backend
   - **Root Directory**: (leave empty)
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
5. Add Environment Variables:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/eduhub
   JWT_SECRET=your-super-secret-key-min-32-characters
   NODE_ENV=production
   ```
6. Click "Create Web Service"
7. **Copy the URL** (e.g., https://eduhub-backend.onrender.com)

#### 3. Deploy Frontend on Render
1. Click "New +" → "Static Site"
2. Connect same GitHub repo
3. Configure:
   - **Name**: eduhub-frontend
   - **Root Directory**: `z-Frontend/eduhub-frontend`
   - **Build Command**: `npm install && npm run build`
   - **Publish Directory**: `dist`
4. Add Environment Variable:
   ```
   VITE_API_URL=https://eduhub-backend.onrender.com
   ```
5. Click "Create Static Site"

#### 4. Done! 🎉
Your app is live at the URLs provided by Render!

---

### Option B: Deploy to Vercel (Frontend) + Railway (Backend)

#### Backend on Railway:
1. Go to https://railway.app
2. Click "Start a New Project" → "Deploy from GitHub repo"
3. Select your repo
4. Add environment variables
5. Copy the deployed URL

#### Frontend on Vercel:
1. Go to https://vercel.com
2. Click "Add New" → "Project"
3. Import your GitHub repo
4. Set:
   - **Root Directory**: `z-Frontend/eduhub-frontend`
   - **Environment Variable**: `VITE_API_URL=your-railway-backend-url`
5. Deploy!

---

### Option C: Deploy to Netlify (Frontend) + Render (Backend)

Similar to above, use Netlify for frontend hosting.

---

## 📝 Important Notes

### MongoDB Setup (Required!)
You MUST set up a MongoDB database:

1. Go to https://www.mongodb.com/atlas
2. Create free account
3. Create a cluster (M0 FREE tier)
4. Get connection string
5. Use it in MONGODB_URI environment variable

### Environment Variables Checklist
- ✅ MONGODB_URI (from MongoDB Atlas)
- ✅ JWT_SECRET (random 32+ character string)
- ✅ NODE_ENV=production
- ✅ VITE_API_URL (your backend URL)

---

## 🔥 Quick Start (Choose One):

**Fastest**: Use Render for both (Option A above)
**Best Performance**: Vercel + Railway (Option B)
**Alternative**: Netlify + Render (Option C)

All options are FREE to start!

---

Need help? The deployment files are already set up in your project.