# 🔐 FIREBASE AUTHENTICATION SETUP GUIDE

**Follow these steps EXACTLY in order!**

---

## ✅ STEP 1: GET YOUR FIREBASE CONFIG (5 minutes)

### **A) Open Firebase Console:**
1. Go to: https://console.firebase.google.com/
2. Click on your project: `ai-easy-cf6ed` (or `prompt-assistant-tool`)

### **B) Get Config:**
1. Click the **gear icon** (⚙️) next to "Project Overview"
2. Click **"Project settings"**
3. Scroll down to **"Your apps"** section
4. If you see a web app (</> icon), click it
5. If NO web app exists:
   - Click **"Add app"** → Choose **Web** (</> icon)
   - App nickname: **"AI Easy Web"**
   - Click **"Register app"**

### **C) Copy the Config:**
You'll see code like this:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyC...",
  authDomain: "ai-easy-cf6ed.firebaseapp.com",
  projectId: "ai-easy-cf6ed",
  storageBucket: "ai-easy-cf6ed.appspot.com",
  messagingSenderId: "1234567890",
  appId: "1:1234567890:web:abc123..."
};
```

**COPY THIS ENTIRE BLOCK!** (You'll paste it in the next step)

---

## ✅ STEP 2: ADD CONFIG TO YOUR AUTH PAGES (10 minutes)

You need to **replace the placeholder config** in **3 files**:

### **Files to Edit:**
1. `public/login.html`
2. `public/signup.html`
3. `public/reset-password.html`

### **How to Edit Each File:**

1. **Open** the file in Notepad or VS Code
2. **Find** this section (near line 170-180):

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_ID",
    appId: "YOUR_APP_ID"
};
```

3. **Replace** it with YOUR config from Step 1
4. **Save** the file
5. **Repeat** for all 3 files

---

## ✅ STEP 3: ENABLE AUTHENTICATION IN FIREBASE (3 minutes)

### **A) Enable Email/Password Auth:**
1. Firebase Console → Left sidebar → **"Build"** → **"Authentication"**
2. Click **"Get started"**
3. Click **"Sign-in method"** tab
4. Click **"Email/Password"**
5. Toggle **"Email/Password"** to **ENABLED** ✅
6. Click **"Save"**

### **B) Enable Google Sign-In:**
1. Still in **"Sign-in method"** tab
2. Click **"Google"**
3. Toggle to **ENABLED** ✅
4. **Project support email**: Select your email from dropdown
5. Click **"Save"**

---

## ✅ STEP 4: CREATE FIRESTORE DATABASE (3 minutes)

### **A) Create Database:**
1. Firebase Console → Left sidebar → **"Build"** → **"Firestore Database"**
2. Click **"Create database"**
3. Choose **"Start in production mode"** (we'll add security rules next)
4. Click **"Next"**
5. **Location**: Choose closest to you (e.g., `us-central` or `europe-west`)
6. Click **"Enable"**

**Wait 1-2 minutes** for database to be created.

### **B) Add Security Rules:**
1. Click **"Rules"** tab
2. **Replace** everything with this:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read/write their own document
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    // Admin can read all users (add your email here)
    match /users/{userId} {
      allow read: if request.auth != null && request.auth.token.email == "aieasyteam@gmail.com";
    }
  }
}
```

3. Click **"Publish"**

---

## ✅ STEP 5: UPDATE YOUR MAIN index.html (5 minutes)

Now we need to protect your main site with authentication!

### **What to do:**

**Open:** `C:\Users\reseg\OneDrive\Documents\prompt-tool-firebase\public\index.html`

**Add this code** RIGHT AFTER the opening `<script type="module">` tag (around line 1):

```javascript
// ============================================
// FIREBASE AUTHENTICATION CHECK
// ============================================
import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js';
import { getAuth, onAuthStateChanged, signOut } from 'https://www.gstatic.com/firebasejs/10.7.1/firebase-auth.js';
import { getFirestore, doc, getDoc, updateDoc, increment, serverTimestamp } from 'https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js';

// REPLACE WITH YOUR FIREBASE CONFIG!
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT.appspot.com",
    messagingSenderId: "YOUR_MESSAGING_ID",
    appId: "YOUR_APP_ID"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

let currentUser = null;
let userPlan = 'free';
let usageCount = 0;
let usageLimit = 10;

// Check auth on page load
onAuthStateChanged(auth, async (user) => {
    if (!user) {
        // Not logged in - redirect to login
        window.location.href = 'login.html';
    } else {
        // Logged in - get user data
        currentUser = user;
        await loadUserData();
    }
});

async function loadUserData() {
    try {
        const userDoc = await getDoc(doc(db, 'users', currentUser.uid));
        if (userDoc.exists()) {
            const data = userDoc.data();
            userPlan = data.plan || 'free';
            usageCount = data.usageCount || 0;
            usageLimit = data.usageLimit || 10;

            // Update last login
            await updateDoc(doc(db, 'users', currentUser.uid), {
                lastLogin: serverTimestamp()
            });

            console.log(`User plan: ${userPlan}, Usage: ${usageCount}/${usageLimit}`);
        }
    } catch (error) {
        console.error('Error loading user data:', error);
    }
}

// Logout function
window.logout = async function() {
    try {
        await signOut(auth);
        window.location.href = 'login.html';
    } catch (error) {
        console.error('Logout error:', error);
    }
};

// Check usage before AI calls
window.checkUsageLimit = async function() {
    if (usageCount >= usageLimit) {
        alert(`You've reached your ${userPlan} plan limit of ${usageLimit} uses. Upgrade to Pro for more!`);
        return false;
    }
    return true;
};

// Increment usage after AI call
window.incrementUsage = async function() {
    try {
        await updateDoc(doc(db, 'users', currentUser.uid), {
            usageCount: increment(1)
        });
        usageCount++;
        console.log(`Usage: ${usageCount}/${usageLimit}`);
    } catch (error) {
        console.error('Error incrementing usage:', error);
    }
};
```

**IMPORTANT:** Replace `YOUR_API_KEY` etc. with YOUR Firebase config!

---

## ✅ STEP 6: ADD USAGE TRACKING TO AI CALLS

Find where you call the Groq API (usually in a function like `callDemoAPI` or similar).

**Before the API call**, add:
```javascript
const canUse = await checkUsageLimit();
if (!canUse) return;
```

**After successful API call**, add:
```javascript
await incrementUsage();
```

**Example:**
```javascript
async function generatePrompt() {
    // CHECK LIMIT FIRST
    const canUse = await checkUsageLimit();
    if (!canUse) return;

    // Make API call
    const response = await callGroqAPI(prompt);

    // INCREMENT USAGE
    await incrementUsage();

    // Show result
    displayResult(response);
}
```

---

## ✅ STEP 7: DEPLOY TO FIREBASE (2 minutes)

**In PowerShell:**

```powershell
cd C:\Users\reseg\OneDrive\Documents\prompt-tool-firebase
firebase deploy --only hosting
```

Wait 2-3 minutes...

---

## ✅ STEP 8: TEST IT! (5 minutes)

### **A) Test Signup:**
1. Visit: `https://YOUR-SITE.web.app/signup.html`
2. Create an account with your email
3. Check your email for verification link
4. Verify email

### **B) Test Login:**
1. Visit: `https://YOUR-SITE.web.app/login.html`
2. Log in with the account you just created
3. Should redirect to main site (index.html)

### **C) Test Google Sign-In:**
1. On login page, click "Continue with Google"
2. Select your Google account
3. Should redirect to main site

### **D) Test Usage Tracking:**
1. On main site, use an AI tool
2. Check browser console (F12) → "Console" tab
3. Should see: `Usage: 1/10`
4. Use it 10 times
5. 11th time should show limit message

---

## 🎉 YOU'RE DONE!

Your site now has:
- ✅ Professional authentication
- ✅ Email/password login
- ✅ Google OAuth
- ✅ Password reset
- ✅ User profiles in Firestore
- ✅ Usage tracking per user
- ✅ Free tier limits (10/day)

---

## 🆘 TROUBLESHOOTING

### **"Redirect loop to login page"**
- Check that Firebase config is correct in index.html
- Check that Firebase is initialized

### **"User document not created"**
- Check Firestore security rules
- Check browser console for errors

### **"Can't sign in with Google"**
- Make sure you enabled Google in Firebase Auth
- Make sure you added support email

### **"Usage not incrementing"**
- Check that you called `await incrementUsage()` after API call
- Check Firestore security rules allow writes

---

## 📞 NEXT STEPS

After authentication works, you can:
1. **Add Stripe** for payments (Session 2)
2. **Build dashboards** (Session 3)
3. **Migrate existing users** from access codes

But first - **GET THIS WORKING!**

Take it step by step. Don't skip steps!

Good luck! 🚀
