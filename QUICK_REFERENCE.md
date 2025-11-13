# Quick Reference Card - INNOVERA Onboarding Page

## 🎬 Change YouTube Videos (Most Common Task)

**Location:** `index.html` - Lines 268, 282, 296

**Find this:**
```html
<iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ"
```

**Change to:**
```html
<iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID"
```

**How to get Video ID:**
- Your YouTube URL: `https://www.youtube.com/watch?v=abc123xyz`
- Your Video ID: `abc123xyz` (everything after `v=`)

---

## 📝 Update Video Info

**Location:** Under each video iframe

**Video 1:** Lines 274-278  
**Video 2:** Lines 288-292  
**Video 3:** Lines 302-306

```html
<h3>Your Title Here</h3>
<p>Your description here.</p>
```

---

## ❓ Update FAQ Content

**Location:** Lines 348-405

**Each FAQ has:**
```html
<span>Your question?</span>        <!-- Update this -->
<!-- and -->
<div class="faq-answer">
    Your answer here.              <!-- Update this -->
</div>
```

**FAQ Locations:**
- FAQ 1: Lines 348-357
- FAQ 2: Lines 360-369
- FAQ 3: Lines 372-381
- FAQ 4: Lines 384-393
- FAQ 5: Lines 396-405

---

## 📧 Change Contact Email

**Location:** Line 391

**Find:**
```html
support@innovera.com
```

**Change to:**
```html
your-email@yourcompany.com
```

---

## 🎨 Change Brand Color

**Find & Replace** all instances:
- Find: `#FF6B35` (current orange)
- Replace: `#YOUR_COLOR` (your brand color)

---

## 📅 Update Copyright Year

**Location:** Line 417

```html
<p>&copy; 2024 INNOVERA. All rights reserved.</p>
```

---

## 🔍 Update SEO (Important for Google)

**Page Title** - Line 6:
```html
<title>Your Title - INNOVERA</title>
```

**Description** - Line 9:
```html
<meta name="description" content="Your description (150-160 characters)">
```

---

## ➕ Add a New Video Card

**Location:** After line 308

**Copy this template:**
```html
<div class="video-card">
    <div class="video-wrapper">
        <iframe 
            src="https://www.youtube.com/embed/YOUR_VIDEO_ID" 
            allowfullscreen
            loading="lazy"
            title="Your Video Title">
        </iframe>
    </div>
    <div class="video-info">
        <div class="video-number">04</div>
        <h3>Your Video Title</h3>
        <p>Your video description.</p>
    </div>
</div>
```

---

## ➕ Add a New FAQ Item

**Location:** After line 405

**Copy this template:**
```html
<div class="faq-item">
    <div class="faq-question" onclick="toggleFAQ(this)">
        <span>Your question here?</span>
        <span class="faq-icon">+</span>
    </div>
    <div class="faq-answer">
        Your answer here.
    </div>
</div>
```

---

## 🚀 Deploy Commands

### GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git push -u origin main
```
Then enable Pages in repository Settings.

### Netlify
1. Go to netlify.com
2. Drag and drop your project folder
3. Done!

### Vercel
1. Push to GitHub
2. Go to vercel.com
3. Import repository
4. Deploy!

---

## 🧪 Testing Checklist

Before deploying:
- [ ] All video IDs updated
- [ ] All videos play correctly
- [ ] FAQ items expand/collapse
- [ ] Mobile view looks good (F12 → Toggle Device Toolbar)
- [ ] No typos in text
- [ ] Contact email is correct
- [ ] Copyright year is current

---

## 📞 Need More Help?

- **Detailed customization:** See `CUSTOMIZATION_GUIDE.md`
- **Deployment steps:** See `DEPLOYMENT_GUIDE.md`
- **Project overview:** See `README.md`

---

## 💡 Pro Tips

1. **Test locally first:** Open `index.html` in your browser before deploying
2. **Save backups:** Keep a copy of your original before making changes
3. **Change one thing at a time:** Easier to find mistakes
4. **Use Find & Replace:** Ctrl+H (Win) or Cmd+H (Mac) in your text editor
5. **Clear cache:** Hard refresh with Ctrl+Shift+R (Win) or Cmd+Shift+R (Mac)

---

**Most common customization time: 15-30 minutes** ⏱️

