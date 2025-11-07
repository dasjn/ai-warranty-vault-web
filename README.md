# AI Warranty Vault - Legal Pages

Legal documentation and support pages for AI Warranty Vault mobile app.

## 📄 Pages Included

- **Privacy Policy** (`privacy-policy.html`) - GDPR-compliant privacy policy
- **Terms of Service** (`terms-of-service.html`) - Complete terms and conditions
- **Delete Account** (`delete-account.html`) - Account deletion instructions
- **Support** (`support.html`) - FAQ and contact information
- **Index** (`index.html`) - Landing page with links to all documents

## 🚀 Setup Instructions

### 1. Create New GitHub Repository

1. Go to https://github.com/new
2. Repository name: `ai-warranty-vault-web`
3. Description: `Legal pages for AI Warranty Vault app`
4. Visibility: **Public** (required for free GitHub Pages)
5. Click "Create repository"

### 2. Upload Files

**Option A - Via GitHub Web Interface:**
```
1. Click "uploading an existing file"
2. Drag all 5 HTML files into the upload area:
   - index.html
   - privacy-policy.html
   - terms-of-service.html
   - delete-account.html
   - support.html
3. Add commit message: "Initial commit - legal pages"
4. Click "Commit changes"
```

**Option B - Via Git:**
```bash
cd web-deploy
git init
git add .
git commit -m "Initial commit - legal pages"
git branch -M main
git remote add origin https://github.com/[your-username]/ai-warranty-vault-web.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to repo Settings → Pages
2. Source: **Deploy from a branch**
3. Branch: **main**
4. Folder: **/ (root)**
5. Click **Save**

Wait 2-5 minutes for deployment.

### 4. Get Your URLs

Your pages will be available at:

```
https://[your-username].github.io/ai-warranty-vault-web/
https://[your-username].github.io/ai-warranty-vault-web/privacy-policy.html
https://[your-username].github.io/ai-warranty-vault-web/terms-of-service.html
https://[your-username].github.io/ai-warranty-vault-web/delete-account.html
https://[your-username].github.io/ai-warranty-vault-web/support.html
```

Replace `[your-username]` with your GitHub username.

### 5. Use in Google Play Console

Copy these URLs to Google Play Console:

**App Content → Privacy Policy:**
```
https://[your-username].github.io/ai-warranty-vault-web/privacy-policy.html
```

**Store Listing → Website:**
```
https://[your-username].github.io/ai-warranty-vault-web/terms-of-service.html
```

**App Content → Data Safety → Account Deletion:**
```
https://[your-username].github.io/ai-warranty-vault-web/delete-account.html
```

**Store Listing → Support Email:**
```
minimalapps.studio@gmail.com
```

**Store Listing → Support Website (optional):**
```
https://[your-username].github.io/ai-warranty-vault-web/support.html
```

## 📝 Updating Pages

To update any page:

1. Edit the HTML file
2. Commit and push changes
3. GitHub Pages auto-updates in 2-5 minutes

## 🎨 Customization

All pages use consistent branding:
- App name: **AI Warranty Vault**
- Contact: **minimalapps.studio@gmail.com**
- Color scheme: Purple gradient (#667eea to #764ba2)
- Material Design icons
- Professional, clean style

To change branding:
1. Find and replace "AI Warranty Vault" with your app name
2. Find and replace "minimalapps.studio@gmail.com" with your email
3. Update color gradients in `<style>` sections if needed

## 📱 For Other Apps

This setup is reusable:
1. Clone this repo
2. Find/replace app name and email
3. Update content specific to your app
4. Deploy to new GitHub Pages repo

## ℹ️ Additional Info

- All pages are standalone (no external dependencies except Google Fonts)
- Mobile-responsive
- GDPR-compliant
- No tracking or analytics
- No cookies

## 📧 Contact

For questions about these pages: minimalapps.studio@gmail.com

---

**Last updated:** November 7, 2025
**Version:** 1.0.0
