# INNOVERA Client Onboarding Page - Customization Guide

This guide shows you exactly where and how to customize your onboarding page. All customization points are clearly marked in the `index.html` file with comments.

## Table of Contents
1. [YouTube Video IDs](#youtube-video-ids)
2. [Video Titles and Descriptions](#video-titles-and-descriptions)
3. [Adding or Removing Video Cards](#adding-or-removing-video-cards)
4. [FAQ Questions and Answers](#faq-questions-and-answers)
5. [Adding or Removing FAQ Items](#adding-or-removing-faq-items)
6. [Contact Information](#contact-information)
7. [SEO and Meta Tags](#seo-and-meta-tags)
8. [Branding Customization](#branding-customization)

---

## YouTube Video IDs

### How to Find Your YouTube Video ID

Your YouTube video ID is the unique code in your video's URL. Here's how to find it:

**Example URL:** `https://www.youtube.com/watch?v=dQw4w9WgXcQ`  
**Video ID:** `dQw4w9WgXcQ` (everything after `v=`)

### Where to Update Video IDs

Look for these lines in `index.html` (around lines 268, 282, 296):

```html
<!-- VIDEO CARD 1 -->
<iframe 
    src="https://www.youtube.com/embed/dQw4w9WgXcQ" 
    allowfullscreen
    loading="lazy"
    title="Getting Started Tutorial">
</iframe>
```

**Replace `dQw4w9WgXcQ` with your actual video ID.**

### Example: Real Customization

**Before:**
```html
<iframe src="https://www.youtube.com/embed/dQw4w9WgXcQ" allowfullscreen loading="lazy" title="Getting Started Tutorial"></iframe>
```

**After (using a Figma tutorial as example):**
```html
<iframe src="https://www.youtube.com/embed/HZuk6Wkx_Eg" allowfullscreen loading="lazy" title="Getting Started Tutorial"></iframe>
```

---

## Video Titles and Descriptions

### Video Card 1 (Lines 274-278)
```html
<div class="video-info">
    <div class="video-number">01</div>
    <h3>Getting Started</h3>  <!-- UPDATE THIS -->
    <p>Learn the basics and set up your account...</p>  <!-- UPDATE THIS -->
</div>
```

### Video Card 2 (Lines 288-292)
```html
<div class="video-info">
    <div class="video-number">02</div>
    <h3>Core Features</h3>  <!-- UPDATE THIS -->
    <p>Explore the main features...</p>  <!-- UPDATE THIS -->
</div>
```

### Video Card 3 (Lines 302-306)
```html
<div class="video-info">
    <div class="video-number">03</div>
    <h3>Advanced Tips</h3>  <!-- UPDATE THIS -->
    <p>Pro tips and best practices...</p>  <!-- UPDATE THIS -->
</div>
```

### Example: Real Customization

**Before:**
```html
<h3>Getting Started</h3>
<p>Learn the basics and set up your account in minutes.</p>
```

**After:**
```html
<h3>Setting Up Your Dashboard</h3>
<p>Learn how to configure your analytics dashboard, connect data sources, and customize your first report in under 10 minutes.</p>
```

---

## Adding or Removing Video Cards

### To Add a New Video Card

Copy this template and paste it after Video Card 3 (after line 308):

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
        <p>Your video description goes here.</p>
    </div>
</div>
```

**Remember to:**
- Update the video number (04, 05, 06, etc.)
- Replace `YOUR_VIDEO_ID` with your actual YouTube video ID
- Update the title and description

### To Remove a Video Card

Simply delete the entire `<div class="video-card">...</div>` block for the video you want to remove.

**Example: Deleting Video Card 2** - Delete lines 280-294

---

## FAQ Questions and Answers

### FAQ Item Structure

Each FAQ item has this structure:

```html
<div class="faq-item">
    <div class="faq-question" onclick="toggleFAQ(this)">
        <span>Your question here?</span>  <!-- UPDATE THIS -->
        <span class="faq-icon">+</span>
    </div>
    <div class="faq-answer">
        Your answer here.  <!-- UPDATE THIS -->
    </div>
</div>
```

### Current FAQ Items Location

| FAQ # | Question | Lines |
|-------|----------|-------|
| 1 | How do I reset my password? | 348-357 |
| 2 | What payment methods do you accept? | 360-369 |
| 3 | Can I change my plan later? | 372-381 |
| 4 | How do I contact support? | 384-393 |
| 5 | Is my data secure? | 396-405 |

### Example: Real Customization

**Before:**
```html
<div class="faq-question" onclick="toggleFAQ(this)">
    <span>How do I reset my password?</span>
    <span class="faq-icon">+</span>
</div>
<div class="faq-answer">
    Click on "Forgot Password" on the login page...
</div>
```

**After:**
```html
<div class="faq-question" onclick="toggleFAQ(this)">
    <span>How do I integrate with Salesforce?</span>
    <span class="faq-icon">+</span>
</div>
<div class="faq-answer">
    Navigate to Settings > Integrations > Salesforce. Click "Connect" and follow the OAuth authentication flow. Once connected, you can sync contacts, leads, and opportunities in real-time.
</div>
```

---

## Adding or Removing FAQ Items

### To Add a New FAQ Item

Copy this template and paste it after the last FAQ item (after line 405):

```html
<div class="faq-item">
    <div class="faq-question" onclick="toggleFAQ(this)">
        <span>Your new question here?</span>
        <span class="faq-icon">+</span>
    </div>
    <div class="faq-answer">
        Your answer here. You can include multiple sentences and paragraphs.
    </div>
</div>
```

### To Remove an FAQ Item

Delete the entire `<div class="faq-item">...</div>` block for the FAQ you want to remove.

---

## Contact Information

### Support Email (Line 391)

**Current:**
```html
Our support team is available 24/7 via email at support@innovera.com...
```

**Update to your email:**
```html
Our support team is available 24/7 via email at help@yourcompany.com...
```

### Other Contact Points to Update

1. **Footer Year** (Line 417):
   ```html
   <p>&copy; 2024 INNOVERA. All rights reserved.</p>
   ```
   Update the year as needed.

2. **Support Hours and Response Time** (Line 391):
   Update "24/7" and "under 2 hours" to match your actual support availability.

---

## SEO and Meta Tags

### Page Title (Line 6)
```html
<title>Client Onboarding - INNOVERA</title>
```

### Meta Description (Line 9)
```html
<meta name="description" content="Welcome to INNOVERA! Get started quickly...">
```

**Best Practice:** Keep between 150-160 characters for optimal search results display.

### Keywords (Line 10)
```html
<meta name="keywords" content="INNOVERA, client onboarding, tutorials, getting started, platform guide">
```

Add your most relevant keywords, separated by commas.

### Open Graph Tags for Social Sharing (Lines 14-18)

Update these for better appearance when your page is shared on social media:

```html
<meta property="og:url" content="https://yourwebsite.com">
<meta property="og:image" content="https://yourwebsite.com/og-image.jpg">
```

**Recommended Image Sizes:**
- Open Graph: 1200 x 630 pixels
- Twitter Card: 1200 x 600 pixels

---

## Branding Customization

### Company Name

**Logo in Header** (Line 221):
```html
<div class="logo">INNOVERA</div>
```

### Brand Colors

The main accent color is `#FF6B35` (orange). To change it, find and replace all instances of `#FF6B35` in the CSS section (lines 27-221) with your brand color.

**Current color locations:**
- Line 218: `.logo` color
- Line 241: Hero accent text
- Line 258: Section label color
- Line 264: Section label line
- Line 302: Video number color
- Line 340: Video card hover border
- Line 363: FAQ hover color
- Line 374: FAQ icon color

### Example: Changing to Blue (#2563eb)

Use Find & Replace (Ctrl+H or Cmd+H):
- Find: `#FF6B35`
- Replace with: `#2563eb`

---

## Quick Checklist for Deployment

Before deploying your page, make sure you've updated:

- [ ] All 3 YouTube video IDs
- [ ] All video titles and descriptions
- [ ] FAQ questions and answers
- [ ] Support email address
- [ ] Copyright year in footer
- [ ] Page title and meta description
- [ ] Open Graph URL and image paths
- [ ] Favicon (add your `favicon.png` to the root directory)
- [ ] Brand colors (if different from orange)

---

## Need Help?

If you have questions about customization, refer to:
- `README.md` - Overview and deployment instructions
- `DEPLOYMENT_GUIDE.md` - Detailed deployment steps for different platforms

**Tip:** Always test your changes locally before deploying. You can open `index.html` directly in your browser to preview changes.

