# How to View and Edit Your Onboarding Page

## 🌐 How to View the Page in Your Browser

Since you're using Cursor (a code editor), double-clicking `index.html` opens it for editing, not viewing. Here are **3 easy ways** to view your page in a browser:

### Method 1: Right-Click in Cursor (Easiest)
1. Right-click on `index.html` in the file explorer sidebar
2. Select **"Reveal in File Explorer"** (Windows) or **"Reveal in Finder"** (Mac)
3. In the file explorer window that opens, double-click `index.html`
4. It will open in your default web browser

### Method 2: Drag and Drop
1. Locate `index.html` in your file explorer
2. Drag the file into your browser window
3. The page will open

### Method 3: Use Live Server Extension
1. In Cursor, install the **"Live Server"** extension (if not already installed)
2. Right-click `index.html` in Cursor
3. Select **"Open with Live Server"**
4. Your page opens in the browser and auto-refreshes when you save changes!

### Method 4: Terminal Command
```bash
# Navigate to your project folder
cd "C:\Users\hweth\OneDrive\Desktop\Innovera\Rapid Prototyping\faqs"

# Open in default browser (Windows)
start index.html

# Or use PowerShell
Invoke-Item index.html
```

---

## 📁 New Modular File Structure

Your project is now organized like this:

```
faqs/
├── index.html                      ← Main page (rarely needs editing now)
├── data/
│   ├── videos.json                 ← EDIT THIS to manage videos
│   └── faqs.json                   ← EDIT THIS to manage FAQs
├── README.md
├── CUSTOMIZATION_GUIDE.md
├── DEPLOYMENT_GUIDE.md
├── QUICK_REFERENCE.md
└── HOW_TO_VIEW_AND_EDIT.md        ← This file
```

**Benefits of this approach:**
- ✅ Edit videos without touching HTML
- ✅ Edit FAQs without touching HTML
- ✅ Easy to add/remove content
- ✅ No risk of breaking the page design
- ✅ Simple JSON format - just text!

---

## ✏️ How to Edit Videos

### Open the file: `data/videos.json`

The format is simple:

```json
[
  {
    "id": 1,
    "number": "01",
    "videoId": "dQw4w9WgXcQ",
    "title": "Getting Started",
    "description": "Learn the basics and set up your account in minutes..."
  },
  {
    "id": 2,
    "number": "02",
    "videoId": "abc123xyz",
    "title": "Your Title Here",
    "description": "Your description here..."
  }
]
```

### To Change a Video:

**1. Get your YouTube video ID:**
   - YouTube URL: `https://www.youtube.com/watch?v=abc123xyz`
   - Video ID: `abc123xyz` (the part after `v=`)

**2. Update the `videoId` field:**
```json
"videoId": "abc123xyz",
```

**3. Update the title and description:**
```json
"title": "Dashboard Setup",
"description": "Learn how to configure your analytics dashboard in 5 minutes."
```

**4. Save the file**

**5. Refresh your browser** - Changes appear instantly!

### To Add a New Video:

Add a new object to the array:

```json
[
  {
    "id": 1,
    "number": "01",
    "videoId": "dQw4w9WgXcQ",
    "title": "Getting Started",
    "description": "Learn the basics..."
  },
  {
    "id": 2,
    "number": "02",
    "videoId": "abc123xyz",
    "title": "Core Features",
    "description": "Explore main features..."
  },
  {
    "id": 4,
    "number": "04",
    "videoId": "YOUR_NEW_VIDEO_ID",
    "title": "Your New Video Title",
    "description": "Your new video description here."
  }
]
```

**Important:** 
- Don't forget commas between objects
- Keep the square brackets `[` and `]`
- Use double quotes `"` not single quotes `'`

### To Remove a Video:

Simply delete the entire object (including the comma):

```json
[
  {
    "id": 1,
    "number": "01",
    "videoId": "dQw4w9WgXcQ",
    "title": "Getting Started",
    "description": "Learn the basics..."
  },
  // Delete this entire block to remove video 2
  {
    "id": 3,
    "number": "03",
    "videoId": "xyz789",
    "title": "Advanced Tips",
    "description": "Pro tips..."
  }
]
```

---

## ❓ How to Edit FAQs

### Open the file: `data/faqs.json`

The format is even simpler:

```json
[
  {
    "id": 1,
    "question": "How do I reset my password?",
    "answer": "Click on 'Forgot Password' on the login page..."
  },
  {
    "id": 2,
    "question": "What payment methods do you accept?",
    "answer": "We accept all major credit cards..."
  }
]
```

### To Change an FAQ:

**1. Find the FAQ you want to change**

**2. Update the question:**
```json
"question": "How do I integrate with Salesforce?",
```

**3. Update the answer:**
```json
"answer": "Navigate to Settings > Integrations > Salesforce. Click 'Connect' and follow the authentication flow."
```

**4. Save and refresh your browser**

### To Add a New FAQ:

Add a new object to the array:

```json
[
  {
    "id": 1,
    "question": "How do I reset my password?",
    "answer": "Click on 'Forgot Password'..."
  },
  {
    "id": 6,
    "question": "Do you offer training?",
    "answer": "Yes! We offer free onboarding sessions for all new customers. Schedule yours in your dashboard."
  }
]
```

### To Remove an FAQ:

Delete the entire object:

```json
[
  {
    "id": 1,
    "question": "How do I reset my password?",
    "answer": "Click on 'Forgot Password'..."
  },
  // This FAQ will be removed - delete the entire block
  {
    "id": 3,
    "question": "Can I change my plan later?",
    "answer": "Yes! You can upgrade or downgrade..."
  }
]
```

---

## 🎯 Quick Editing Workflow

### Typical editing session:

1. **Open Cursor** (your code editor)
2. **Open the JSON file** you want to edit:
   - Videos: `data/videos.json`
   - FAQs: `data/faqs.json`
3. **Make your changes** (update text, add/remove items)
4. **Save** (Ctrl+S or Cmd+S)
5. **View in browser** (use one of the methods above)
6. **Refresh browser** (F5 or Ctrl+R) to see changes

---

## 📝 Real Example: Complete FAQ Update

### Before (`data/faqs.json`):
```json
[
  {
    "id": 1,
    "question": "How do I reset my password?",
    "answer": "Click on 'Forgot Password' on the login page. Enter your email address and we'll send you a secure link to reset your password. The link expires after 24 hours for security purposes."
  }
]
```

### After (Updated for your business):
```json
[
  {
    "id": 1,
    "question": "How do I schedule a demo?",
    "answer": "Visit our website and click 'Schedule Demo' in the top navigation. Choose a time that works for you, and one of our product specialists will walk you through INNOVERA's features tailored to your needs."
  }
]
```

**Save → Refresh browser → Done!**

---

## 🎨 Real Example: Complete Video Update

### Before (`data/videos.json`):
```json
{
  "id": 1,
  "number": "01",
  "videoId": "dQw4w9WgXcQ",
  "title": "Getting Started",
  "description": "Learn the basics and set up your account in minutes. We'll walk you through the initial configuration and key settings."
}
```

### After (Real video from your YouTube):
```json
{
  "id": 1,
  "number": "01",
  "videoId": "4f3-f9MQg0w",
  "title": "Platform Overview",
  "description": "Get a complete overview of INNOVERA's dashboard, learn where everything is located, and understand the core workflow. This 6-minute video covers navigation, key features, and your first steps."
}
```

**Save → Refresh browser → Your actual video appears!**

---

## ⚠️ Common Mistakes to Avoid

### JSON Formatting Errors

❌ **WRONG - Missing comma:**
```json
[
  {
    "id": 1,
    "question": "Question 1?"
    "answer": "Answer 1"
  }
]
```

✅ **CORRECT - Has comma:**
```json
[
  {
    "id": 1,
    "question": "Question 1?",
    "answer": "Answer 1"
  }
]
```

---

❌ **WRONG - Single quotes:**
```json
{
  'question': 'My question?'
}
```

✅ **CORRECT - Double quotes:**
```json
{
  "question": "My question?"
}
```

---

❌ **WRONG - Extra comma at end:**
```json
[
  {
    "id": 1,
    "question": "Question?"
  },
]
```

✅ **CORRECT - No comma after last item:**
```json
[
  {
    "id": 1,
    "question": "Question?"
  }
]
```

---

## 🔧 Troubleshooting

### Problem: "Page is blank / Videos not showing"

**Solution 1: Check Browser Console**
1. Open your browser's developer tools (F12)
2. Click the "Console" tab
3. Look for error messages
4. Common issue: JSON syntax error

**Solution 2: Validate Your JSON**
1. Copy your JSON content from `videos.json` or `faqs.json`
2. Go to [jsonlint.com](https://jsonlint.com)
3. Paste and click "Validate JSON"
4. Fix any errors it finds

**Solution 3: Check File Paths**
Make sure your folder structure is correct:
```
faqs/
├── index.html          ← Must be in root
└── data/
    ├── videos.json     ← Must be inside 'data' folder
    └── faqs.json       ← Must be inside 'data' folder
```

### Problem: "Changes not showing up"

**Solution:**
1. Make sure you saved the file (Ctrl+S / Cmd+S)
2. Hard refresh your browser:
   - Windows: Ctrl+Shift+R
   - Mac: Cmd+Shift+R
3. Check if you edited the correct file

### Problem: "CORS error" or "Failed to fetch"

**This happens when:**
- You opened `index.html` directly with `file://` protocol
- JSON files can't be loaded due to browser security

**Solution - Use a local server:**

**Option 1: Live Server in Cursor**
1. Install "Live Server" extension in Cursor
2. Right-click `index.html`
3. Select "Open with Live Server"

**Option 2: Python (if installed)**
```bash
cd "C:\Users\hweth\OneDrive\Desktop\Innovera\Rapid Prototyping\faqs"
python -m http.server 8000
# Then open: http://localhost:8000
```

**Option 3: Node.js (if installed)**
```bash
npx http-server -p 8000
# Then open: http://localhost:8000
```

---

## 💡 Pro Tips

1. **Keep a backup** - Copy your JSON files before making major changes
2. **Test incrementally** - Make one change at a time, then test
3. **Use a JSON validator** - Check your syntax at jsonlint.com
4. **Use Live Server** - Auto-refresh saves time while editing
5. **Pretty print** - Use proper indentation for readability (most editors do this automatically)

---

## 📊 Comparison: Old vs New Way

### Old Way (Single HTML File):
```
❌ Edit HTML directly
❌ Risk breaking page design
❌ Hard to find what to change
❌ Need to understand HTML
❌ Line numbers change when adding content
```

### New Way (Modular JSON):
```
✅ Edit simple JSON files
✅ Can't break page design
✅ Clear, organized structure
✅ No HTML knowledge needed
✅ Add unlimited content easily
```

---

## 🚀 Next Steps

1. **Right now:** Open `index.html` in your browser using Method 1 above
2. **Then:** Open `data/videos.json` and change one video title
3. **Save and refresh** your browser to see the change
4. **When ready:** Replace the placeholder YouTube IDs with your real videos
5. **Finally:** Update all FAQs to match your business needs

---

**You now have a professional, easy-to-maintain onboarding page!** 🎉

Questions? Check the other guides in your project folder.

