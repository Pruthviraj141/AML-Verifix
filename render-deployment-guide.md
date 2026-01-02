# 🚀 Render Deployment Guide (5 minutes)

## Step 1: Create Web Service
1. Go to [render.com](https://render.com)
2. Sign up with GitHub
3. Click "New +" → "Web Service"

## Step 2: Connect Repository
1. Connect your GitHub repository
2. Render auto-detects Python apps

## Step 3: Configure Build Settings
```
Name: pict-hack-kyc (or your choice)
Region: Choose closest to you
Branch: main
Root Directory: (leave empty)
Runtime: Python 3
```

## Step 4: Build and Deploy Settings
```
Build Command: pip install -r requirements.txt
Start Command: uvicorn main:app --host 0.0.0.0 --port $PORT
```

## Step 5: Environment Variables
Add these in the "Environment" section:
```
PORT=10000
PYTHON_VERSION=3.11.0
```

## Step 6: Deploy
1. Click "Create Web Service"
2. Wait 5 minutes for deployment
3. Your app will be live!

**Total Time: 5 minutes**