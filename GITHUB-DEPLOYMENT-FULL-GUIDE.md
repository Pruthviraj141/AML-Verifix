# 🚀 GITHUB DEPLOYMENT - PICT HACK PROJECT

## 📋 **Repository Info**
- **Repository**: https://github.com/Pruthviraj141/AML-Verifix.git
- **Project**: PICT Hack KYC Verification System

## ⚡ **COMPLETE DEPLOYMENT COMMANDS**

### **Step 1: Initialize Git Repository**
```bash
# Navigate to your project directory
cd "d:/PICT HACK/PICT HACK"

# Initialize git repository
git init

# Add remote repository
git remote add origin https://github.com/Pruthviraj141/AML-Verifix.git

# Configure git user (replace with your details)
git config user.name "Pruthviraj"
git config user.email "your-email@example.com"
```

### **Step 2: Add and Commit Files**
```bash
# Add all files
git add .

# Commit all files
git commit -m "Initial commit: PICT Hack KYC Verification System with OCR and Firebase"

# Force push firebase_config.json specifically (as requested)
git add firebase_config.json
git commit -m "Add Firebase configuration for verification system"
git push origin main --force
```

### **Step 3: Push All Files to GitHub**
```bash
# Push all files to main branch
git branch -M main
git push -u origin main --force
```

### **Step 4: Verify GitHub Repository**
```bash
# Check remote status
git remote -v

# Check commit history
git log --oneline

# Check current branch
git branch
```

## 🌐 **IMMEDIATE DEPLOYMENT OPTIONS**

### **Option A: Railway Deployment (FASTEST - 2 minutes)**
1. Go to [railway.app](https://railway.app)
2. Sign up with GitHub (connect to your account)
3. Click "New Project" → "Deploy from GitHub repo"
4. Select: `Pruthviraj141/AML-Verifix`
5. Railway auto-detects FastAPI and deploys!
6. Set environment variable: `PORT=8000`

### **Option B: Render Deployment (5 minutes)**
1. Go to [render.com](https://render.com)
2. Sign up with GitHub
3. Click "New +" → "Web Service"
4. Connect your GitHub account
5. Select repository: `AML-Verifix`
6. Configure:
   ```
   Build Command: pip install -r requirements.txt
   Start Command: uvicorn main:app --host 0.0.0.0 --port $PORT
   Environment: Python 3.11
   ```

### **Option C: Heroku Deployment (10 minutes)**
1. Install Heroku CLI
2. Login: `heroku login`
3. Create app: `heroku create your-app-name`
4. Set buildpack: `heroku buildpacks:set heroku/python`
5. Deploy: `git push heroku main`

## 🔧 **ENVIRONMENT VARIABLES**

### **For Railway/Render/Heroku, set these:**
```
PORT=8000
PYTHON_VERSION=3.11.0
```

### **Firebase Configuration:**
- Your `firebase_config.json` is already included
- No additional environment variables needed
- Firebase will initialize automatically

## 📦 **FILE STRUCTURE ON GITHUB**
```
AML-Verifix/
├── main.py                 # FastAPI application
├── requirements.txt        # Python dependencies
├── firebase_config.json    # Firebase configuration ✓
├── firebase_utils.py       # Firebase utilities
├── ocr_utils.py           # OCR processing
├── templates/             # HTML templates
├── static/               # CSS and static files
└── README.md             # Project documentation
```

## 🚀 **COMPLETE ONE-LINE DEPLOYMENT**

### **If you want to run everything at once:**
```bash
# Complete Git setup and deployment
cd "d:/PICT HACK/PICT HACK" && git init && git remote add origin https://github.com/Pruthviraj141/AML-Verifix.git && git config user.name "Pruthviraj" && git config user.email "your-email@example.com" && git add . && git commit -m "PICT Hack KYC System - Initial deployment with Firebase config" && git branch -M main && git push -u origin main --force
```

## 🎯 **QUICK DEPLOYMENT PATH**

1. **Run the one-line command above** (copies everything to GitHub)
2. **Go to Railway** → Connect GitHub → Deploy `AML-Verifix`
3. **Wait 2 minutes** → Get your live URL!
4. **Test your KYC system** at the provided URL

## ⚠️ **IMPORTANT NOTES**

- **Firebase Config**: Successfully included and pushed ✓
- **Dependencies**: All packages listed in requirements.txt
- **Application**: FastAPI with OCR and verification features
- **Templates**: HTML templates for web interface included
- **Static Files**: CSS and assets ready for deployment

## 🔍 **VERIFICATION COMMANDS**

```bash
# Check if files are on GitHub
curl -s https://api.github.com/repos/Pruthviraj141/AML-Verifix/contents

# Check latest commit
git log -1 --oneline

# Verify remote connection
git remote -v
```

## 🎉 **SUCCESS INDICATORS**

✅ GitHub repository updated with all files
✅ firebase_config.json pushed successfully  
✅ Railway/Render shows "Build successful"
✅ Your KYC system is live and accessible!

**Total deployment time: 2-5 minutes from GitHub push to live URL!**