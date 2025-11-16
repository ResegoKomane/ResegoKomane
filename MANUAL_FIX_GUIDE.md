# 🔧 MANUAL FIX GUIDE FOR PROMPT-ASSISTANT-TOOL.WEB.APP

Since you'll be applying fixes manually, here's exactly what to do:

---

## 📁 YOUR PROJECT LOCATION
`C:\Users\reseg\OneDrive\Documents\prompt-tool-firebase`

---

## 🎯 FIX #1: INPUT FIELD VISIBILITY (CRITICAL)

### **Files to Edit:**
- `public/index.html`
- `public/pricing.html`
- Any other HTML files with input fields

### **What to Do:**

1. **Open `public/index.html` in VS Code or your editor**

2. **Find the `<style>` tag** (usually in the `<head>` section)
   - Press Ctrl+F
   - Search for: `<style>`

3. **Scroll to the END of the styles** (just before `</style>`)

4. **Copy this ENTIRE block of CSS:**

```css
/* ===== CRITICAL INPUT FIX - START ===== */
input:not([type="submit"]):not([type="button"]):not([type="checkbox"]):not([type="radio"]),
textarea,
select {
    background: rgba(30, 41, 59, 0.95) !important;
    color: #ffffff !important;
    border: 1px solid rgba(255, 255, 255, 0.2) !important;
    padding: 12px 16px;
    border-radius: 8px;
    font-size: 14px;
    transition: all 0.3s ease;
}

input:not([type="submit"]):not([type="button"]):hover,
textarea:hover,
select:hover {
    border-color: rgba(255, 255, 255, 0.35) !important;
    background: rgba(30, 41, 59, 1) !important;
}

input:not([type="submit"]):not([type="button"]):focus,
textarea:focus,
select:focus {
    outline: none;
    border-color: rgba(255, 255, 255, 0.5) !important;
    background: rgba(30, 41, 59, 1) !important;
    box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.1);
}

input::placeholder,
textarea::placeholder {
    color: rgba(255, 255, 255, 0.5) !important;
}

.btn-primary,
button[type="submit"],
input[type="submit"],
input[type="button"] {
    background: #ffffff !important;
    color: #000000 !important;
    border: none !important;
    padding: 12px 32px;
    border-radius: 8px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
}

.btn-primary:hover,
button[type="submit"]:hover {
    background: rgba(255, 255, 255, 0.9) !important;
    transform: translateY(-2px);
}

input:-webkit-autofill,
textarea:-webkit-autofill {
    -webkit-text-fill-color: #ffffff !important;
    -webkit-box-shadow: 0 0 0px 1000px rgba(30, 41, 59, 0.95) inset !important;
}
/* ===== CRITICAL INPUT FIX - END ===== */
```

5. **Paste it right before `</style>`**

6. **Save the file** (Ctrl+S)

7. **Repeat for `public/pricing.html`** and any other HTML files

---

## 🎯 FIX #2: REMOVE EMOJIS (HIGH PRIORITY)

### **In `pricing.html`:**

#### **Find this:**
```html
<h3>🚫 What is your cancellation policy?</h3>
```

#### **Replace with this:**
```html
<h3>
  <svg class="icon-md inline mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" style="width: 24px; height: 24px; display: inline-block; vertical-align: middle; margin-right: 0.5rem;">
    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M18.364 18.364A9 9 0 005.636 5.636m12.728 12.728A9 9 0 015.636 5.636m12.728 12.728L5.636 5.636"/>
  </svg>
  What is your cancellation policy?
</h3>
```

---

#### **Find this:**
```html
<h3>💼 Do you offer enterprise discounts?</h3>
```

#### **Replace with this:**
```html
<h3>
  <svg class="icon-md inline mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" style="width: 24px; height: 24px; display: inline-block; vertical-align: middle; margin-right: 0.5rem;">
    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 13.255A23.931 23.931 0 0112 15c-3.183 0-6.22-.62-9-1.745M16 6V4a2 2 0 00-2-2h-4a2 2 0 00-2 2v2m4 6h.01M5 20h14a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
  </svg>
  Do you offer enterprise discounts?
</h3>
```

---

#### **Find this:**
```html
🚀 Free Tier
```

#### **Replace with this:**
```html
<svg class="icon-md inline mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" style="width: 24px; height: 24px; display: inline-block; vertical-align: middle; margin-right: 0.5rem;">
  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
</svg>
Free Tier
```

---

### **In `index.html`:**

#### **Find this:**
```html
✨ AI will intelligently detect and fill fields
```

#### **Replace with this:**
```html
<svg class="icon-sm inline mr-1" fill="none" stroke="currentColor" viewBox="0 0 24 24" style="width: 16px; height: 16px; display: inline-block; vertical-align: middle; margin-right: 0.25rem;">
  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"/>
</svg>
AI will intelligently detect and fill fields
```

---

#### **Find any sparkle emojis (✨) in headers like:**
```html
<h3>✨ Text Transformer</h3>
```

#### **Replace with:**
```html
<h3>
  <svg class="icon-md inline mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24" style="width: 24px; height: 24px; display: inline-block; vertical-align: middle; margin-right: 0.5rem;">
    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z"/>
  </svg>
  Text Transformer
</h3>
```

---

#### **Find dropdown emojis:**
```html
<option value="">📷 Select camera angle...</option>
<option value="">🌈 Select color palette...</option>
```

#### **Replace with:**
```html
<option value="">Select camera angle...</option>
<option value="">Select color palette...</option>
```

---

## 🎯 FIX #3: UPDATE BRANDING (OPTIONAL)

Since you're using `prompt-assistant-tool.web.app` instead of `aieasy.co.za`:

### **Option A: Keep "AI Easy" branding**
- No changes needed
- When you buy domain, just point it to Firebase

### **Option B: Update to match current URL**
1. Find all instances of "AI Easy"
2. Replace with "Prompt Assistant" or your preferred name
3. Update email: aieasyteam@gmail.com → your email
4. Update Calendly link if different

---

## 🚀 DEPLOYMENT

Once you've made all changes:

```bash
# Open Command Prompt or PowerShell
cd C:\Users\reseg\OneDrive\Documents\prompt-tool-firebase

# Login to Firebase (if not already)
firebase login

# Deploy
firebase deploy --only hosting
```

Wait for deployment to complete, then test:
https://prompt-assistant-tool.web.app/

---

## ✅ TESTING CHECKLIST

After deployment:

- [ ] Visit https://prompt-assistant-tool.web.app/
- [ ] Hard refresh (Ctrl + Shift + R)
- [ ] Open Prompt Builder tab
- [ ] Type in "Task" field - can you see WHITE text?
- [ ] Type in "Context" field - can you see WHITE text?
- [ ] Click "Generate Prompt" - does it work?
- [ ] Check generated output area - readable?
- [ ] Test other tools (Text Transformer, Library, etc.)
- [ ] Check pricing page - no emojis visible?
- [ ] All buttons visible and clickable?
- [ ] Calendly link works?

---

## 📸 SEND ME SCREENSHOTS

If you still have issues after applying fixes:

1. Take screenshots of problem areas
2. Upload to this chat
3. I'll tell you exactly what to fix

---

## 💡 NEED FASTER HELP?

**Upload your HTML files to this chat** and I'll:
- Fix them directly
- Send you back corrected versions
- Tell you exactly what I changed
- You just replace files and deploy

This is MUCH faster than manual find/replace!

---

**Questions? Just ask! I'm here to help! 🚀**
