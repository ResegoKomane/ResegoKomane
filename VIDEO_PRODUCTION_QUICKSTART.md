# 🎬 VIDEO PRODUCTION QUICK-START GUIDE

**Goal:** Get from zero to published video in minimum time

**For:** Complete beginners who've never made a tutorial video

---

## ⚡ THE FASTEST PATH (2-3 HOURS TOTAL)

### **Option 1: Screen Recording Only (Easiest)**
No camera, no fancy editing - just you, your screen, and your voice.

**Tools Needed:**
- OBS Studio (free)
- Your computer's built-in microphone
- Web browser

**Steps:**
1. Download OBS Studio (10 min)
2. Setup recording (10 min)
3. Practice script once (10 min)
4. Record 3-5 minute tutorial (20 min)
5. Trim beginning/end in OBS (5 min)
6. Upload to YouTube (10 min)
7. Total: ~65 minutes

**Best for:** Video #1-#4 (tool tutorials)

---

### **Option 2: Screen + Webcam (More Personal)**
Show your face in corner while demonstrating.

**Tools Needed:**
- OBS Studio (free)
- Webcam (built-in laptop camera is fine)
- Good lighting (window or desk lamp)

**Steps:**
1. Setup OBS with screen + webcam (15 min)
2. Test lighting and audio (10 min)
3. Record tutorial (30 min)
4. Basic edit in DaVinci Resolve (30 min)
5. Upload to YouTube (10 min)
6. Total: ~95 minutes

**Best for:** Video #8-#10 (enterprise, personal story)

---

## 🎙️ RECORDING SETUP (STEP-BY-STEP)

### **Download & Install OBS Studio**

1. Go to: https://obsproject.com
2. Click "Download OBS Studio"
3. Choose your OS (Windows/Mac/Linux)
4. Run installer
5. Accept defaults
6. Open OBS Studio

**First Launch:**
- Auto-Configuration Wizard will appear
- Click "Next"
- Choose "Optimize for recording"
- Keep all defaults
- Click "Apply Settings"

---

### **Create Your First Scene**

**Scene = A recording layout (screen + audio + webcam)**

#### **For Screen-Only Videos:**

1. In OBS, under "Scenes":
   - Click "+" button
   - Name: "Screen Recording"
   - Click "OK"

2. Under "Sources":
   - Click "+" button
   - Choose "Display Capture" (Mac: "Screen Capture")
   - Name: "My Screen"
   - Click "OK"
   - Select your monitor
   - Click "OK"

3. Add Audio:
   - Click "+" under Sources
   - Choose "Audio Input Capture"
   - Name: "Microphone"
   - Select your microphone
   - Click "OK"

4. Test Audio:
   - Speak normally
   - Watch audio meter (should be green, touching yellow)
   - If too quiet: Right-click audio source → Filters → Gain
   - Add +5dB to +10dB if needed

**You're ready to record!**

---

#### **For Screen + Webcam Videos:**

1. Follow steps above for screen recording

2. Add Webcam:
   - Click "+" under Sources
   - Choose "Video Capture Device"
   - Name: "Webcam"
   - Select your camera
   - Click "OK"

3. Position Webcam:
   - Drag webcam to bottom-right corner
   - Resize to about 20% of screen
   - Hold Shift while resizing to keep proportions

4. Add Circle Border (Optional but Professional):
   - Right-click webcam source
   - Filters → Add → "Crop/Pad"
   - OR use free circle overlay PNG from Google

**You're ready to record!**

---

## 🎬 RECORDING YOUR FIRST VIDEO

### **Pre-Recording Checklist**

**Environment:**
- [ ] Quiet room (turn off fans, AC, music)
- [ ] Close all unnecessary apps
- [ ] Silence phone notifications
- [ ] Close Slack, email, messaging apps
- [ ] Hang "Recording - Do Not Disturb" sign if needed

**Browser Setup:**
- [ ] Open aieasy.co.za
- [ ] Clear browsing history (clean demo)
- [ ] Set zoom to 125% (easier to read on video)
- [ ] Prepare demo examples
- [ ] Have script on phone or second monitor

**Audio Check:**
- [ ] Speak at normal volume
- [ ] Check audio meter in OBS (green/yellow, not red)
- [ ] Listen with headphones - any background noise?
- [ ] Position mic 6-12 inches from mouth

---

### **Recording Process**

#### **Method 1: Record in One Take (Fastest)**

1. Press "Start Recording" in OBS
2. Count down: "3, 2, 1..."
3. Start script
4. Don't stop if you make small mistakes
5. Just pause, collect yourself, and continue
6. Finish entire script
7. Press "Stop Recording"
8. Watch recording
9. If terrible, delete and try again
10. If "good enough," keep it!

**Pros:** Fast, authentic, natural
**Cons:** Might have some "ums" and pauses
**Best for:** Your first video (momentum > perfection)

---

#### **Method 2: Record in Sections (Better Quality)**

Break video into 3-5 sections:

**For Platform Overview Video:**
1. Section 1: Hook (0:00-0:30)
2. Section 2: Problem (0:30-1:00)
3. Section 3: Demo (1:00-2:30)
4. Section 4: Tour (2:30-3:00)
5. Section 5: CTA (3:00-4:00)

**For Each Section:**
1. Press "Start Recording"
2. Record that section (1-2 min)
3. Press "Stop Recording"
4. Watch it back
5. If good, move to next section
6. If bad, delete and re-record

**Pros:** Higher quality, easier to fix mistakes
**Cons:** Takes longer, requires editing
**Best for:** Video #2 onwards

---

### **Recording Tips**

**Voice:**
- Speak 10% louder than normal conversation
- Speak 10% slower than normal
- Vary your tone (not monotone)
- Smile while talking (it shows in your voice!)
- Stand up while recording (more energy)

**Cursor:**
- Move cursor slowly and deliberately
- Highlight what you're talking about
- Don't make jumpy, erratic movements
- Pause cursor when explaining something

**Pacing:**
- Don't rush - viewers can't pause you in real-time
- Pause between major points
- Give time for viewers to read screen
- If showing output, let it sit for 2-3 seconds

**Energy:**
- High energy at start (hook!)
- Maintain enthusiasm throughout
- Get excited about the cool parts
- End with strong CTA

---

## ✂️ BASIC EDITING

### **Option 1: No Editing (Fastest)**

If you recorded in one clean take:
1. Open recording file
2. Watch first 10 seconds
3. Note timestamp when you actually start
4. Note timestamp when you finish
5. Use OBS Remux or online trimmer to cut start/end
6. Export
7. Done!

**Time:** 10 minutes
**Best for:** First video or if time-constrained

---

### **Option 2: Basic Editing (Better)**

**Tool: DaVinci Resolve (Free)**

1. Download from: https://www.blackmagicdesign.com/products/davinciresolve
2. Install DaVinci Resolve (not paid Studio version)
3. Open DaVinci Resolve

**Import & Edit:**

1. Create New Project
   - Name: "AI_Easy_Video_1"
   - Click "Create"

2. Import Footage
   - Drag video files into "Media Pool"

3. Create Timeline
   - Drag clips to timeline at bottom
   - Arrange in order

4. Cut Out Mistakes
   - Play through video
   - When you find a mistake:
     - Press "B" (blade tool)
     - Click to cut before and after mistake
     - Press "A" (select tool)
     - Click segment
     - Press "Delete"
   - Clips automatically join together

5. Add Text Overlays (Optional)
   - Click "Effects Library"
   - Find "Text"
   - Drag to timeline above video
   - Edit text in viewer
   - Resize and position

6. Export Video
   - Click "Deliver" tab
   - Format: MP4
   - Codec: H.264
   - Resolution: 1920x1080
   - Quality: Automatic
   - Click "Add to Render Queue"
   - Click "Render All"

**Time:** 1-2 hours for first video
**Time:** 30 min after you learn the basics

---

### **Option 3: Professional Editing (Best)**

Same as Option 2, plus:

**Intro (3-5 seconds):**
- Title card with "AI Easy"
- Simple fade in

**Text Overlays:**
- "60 seconds" when you mention speed
- "R99/month" when discussing pricing
- "aieasy.co.za" multiple times

**Background Music:**
- Download from YouTube Audio Library (free)
- Volume: -20dB (very quiet, just ambience)
- Fade in/out at start/end

**Outro (10 seconds):**
- Text: "Try AI Easy Free"
- Text: "aieasy.co.za"
- Text: "Subscribe for more tutorials"

**Captions:**
- Auto-generate in YouTube after upload
- OR add manually in DaVinci Resolve

**Time:** 2-3 hours
**Best for:** Video #3 onwards when you have workflow

---

## 🎨 CREATING THUMBNAILS

**Tool: Canva (Free)**

### **Quick Thumbnail (5 min):**

1. Go to canva.com
2. Search "YouTube Thumbnail"
3. Choose template with:
   - Dark background
   - Bold text
   - Simple layout
4. Edit text: "Stop Wasting Hours on AI Prompts"
5. Change colors to match brand:
   - Background: Black
   - Text: White
   - Accent: Gold or blue
6. Add aieasy.co.za URL
7. Download as PNG
8. Done!

### **Professional Thumbnail (15 min):**

**Elements to Include:**
- Large, readable text (6-8 words max)
- Contrasting colors (black bg, white text)
- Your face (if comfortable) - increases clicks
- Number if relevant ("60 Seconds")
- Emotional expression (surprised, excited)
- URL: aieasy.co.za

**Templates:**
- "Stop Wasting Hours on [X]"
- "How to [Result] in [Time]"
- "[Number] [Things] to [Benefit]"
- "The [Adjective] Way to [Action]"

**Design Tips:**
- Text readable on phone screen
- High contrast (black/white, yellow/black)
- Consistent style across all videos
- Faces outperform text-only by 30%

---

## 📤 UPLOADING TO YOUTUBE

### **Step-by-Step:**

1. Go to youtube.com
2. Click camera icon (top right)
3. Click "Upload video"
4. Drag video file or click "Select Files"
5. While uploading, fill out:

**Title:**
- Front-load benefit or hook
- Include keywords (AI tools, South Africa)
- 60 characters max for mobile
- Example: "Stop Wasting Hours on AI Prompts | AI Easy Demo"

**Description:**
- First 2 lines appear in search (make them count)
- Explain video value
- Include timestamps
- Include links (website, social, email)
- 3-5 paragraphs minimum
- Keywords naturally integrated

**Thumbnail:**
- Click "Upload thumbnail"
- Select your PNG from Canva
- Verify it looks good in preview

**Playlist:**
- Add to "AI Easy Tutorials" playlist
- (Create playlist if first video)

**Tags:**
- 10-15 tags
- Include: AI tools, prompt engineering, South Africa
- Mix broad and specific
- Check what competitors use

**Not Made for Kids:** Select "No"

**Visibility:**
- Start with "Unlisted" to test
- When ready, change to "Public"

6. Click "Next" → "Next" → "Publish"

---

## 📱 UPLOADING TO LINKEDIN

**CRITICAL: Upload Native Video, NOT YouTube Link**

YouTube links get way less reach on LinkedIn. Always upload video file directly.

### **Step-by-Step:**

1. Click "Start a post" on LinkedIn
2. Click "Video" icon
3. Upload your video file (same one as YouTube)
4. While uploading:

**Add Captions:**
- LinkedIn auto-generates captions
- OR upload SRT file (more accurate)

**Write Post:**
- First 3 lines visible before "See more"
- Make them count!
- Use line breaks for readability
- Include emojis sparingly (1-2 max)
- Clear call to action
- Website link

**Example Post Structure:**
```
🚀 [Hook - Attention grabber]

[Video explanation]

[Bullet points of value]
✅ Benefit 1
✅ Benefit 2
✅ Benefit 3

[Tool/platform info]

[Link to website]

---

[Question to encourage comments]

[Hashtags - 8-12]
```

**Hashtags:**
- Mix popular (#AITools) and niche (#SouthAfricanTech)
- 8-12 hashtags
- Research: Check what's trending in your space

**Timing:**
- Best times: Mon-Fri, 8-10am or 1-3pm SAT
- Avoid: Late night, weekends (lower engagement)

5. Click "Post"

---

## 📊 ANALYTICS TO TRACK

### **YouTube Studio Metrics:**

**First 48 Hours:**
- Views (how many?)
- Click-through rate (CTR) on thumbnail (aim for 4%+)
- Average view duration (aim for 50%+)
- Traffic sources (where are people coming from?)

**First Week:**
- Total views
- Watch time (hours)
- Subscribers gained
- Comments and likes
- Shares

**Retention Graph (Most Important!):**
- Where do people drop off?
- Improve those sections in next video
- Hook working? (Do people watch past 30 seconds?)

---

### **LinkedIn Metrics:**

**First 24 Hours:**
- Views
- Engagement rate (likes + comments / views)
- Profile visits (are people clicking through?)
- Click-throughs to website

**First Week:**
- Total reach
- New followers
- Shares (big signal!)
- Comments (quality > quantity)

---

## 🎯 SUCCESS METRICS

### **Video #1 (Realistic Goals):**

**Minimum Success:**
- 100 views (YouTube + LinkedIn combined)
- 50% average watch time
- 5 comments
- 10 likes
- 3 shares

**Good Success:**
- 300 views
- 60% average watch time
- 15 comments
- 30 likes
- 10 shares

**Excellent Success:**
- 500+ views
- 70% average watch time
- 25+ comments
- 50+ likes
- 20+ shares

**Remember:** Your first video won't go viral. That's okay. You're learning and building momentum.

---

## 🚫 COMMON MISTAKES (AVOID THESE!)

### **1. Perfectionism Paralysis**
- Don't spend 20 hours editing a 4-minute video
- Ship "good enough" and improve next time
- Your 10th video will be way better than your 1st

### **2. No Clear CTA**
- Every video MUST end with action
- "Visit aieasy.co.za" - clear and simple
- Put URL on screen in last 10 seconds

### **3. Talking Too Fast**
- Nerves make people rush
- Speak 20% slower than feels natural
- Pause between sections

### **4. Poor Audio**
- Good audio > Good video
- Test before recording
- Use headphones to check
- Invest in $50 USB mic if needed

### **5. Boring First 10 Seconds**
- Hook immediately: "Watch me do X in Y seconds"
- Don't waste time on long intros
- Get to value fast

### **6. No Engagement**
- Respond to comments within 24 hours
- Ask questions to encourage discussion
- Thank people for watching

### **7. Inconsistent Posting**
- Better to post weekly for 10 weeks
- Than to post 3 videos then disappear
- Consistency builds audience

---

## 💡 PRO TIPS

### **Before Recording:**
- Restart computer (fresh, fast)
- Clear browser cache (clean demo)
- Close everything except what you need
- Drink water (prevents mouth clicks)
- Do vocal warm-up (hum, lip trill)

### **While Recording:**
- Stand up (more energy in voice)
- Smile (you can hear it!)
- Point at screen elements
- Use hand gestures (even if not on camera)
- Take breaks every 20 min

### **After Recording:**
- Watch immediately while fresh
- Note what felt awkward (improve next time)
- Save project files (in case need to re-export)
- Backup footage before editing

---

## 🎬 YOUR FIRST VIDEO WORKFLOW

**Total Time: 2-3 hours**

1. **Setup OBS** (15 min)
   - First time only
   - Screen capture + audio

2. **Prepare Demo** (15 min)
   - Open aieasy.co.za
   - Load examples
   - Have script ready

3. **Record** (30 min)
   - Do 2-3 full takes
   - Pick best one
   - Or record in sections

4. **Quick Edit** (30 min)
   - Trim start/end
   - Cut long pauses
   - Add text overlays (optional)

5. **Thumbnail** (10 min)
   - Canva template
   - Edit text
   - Download

6. **Upload YouTube** (15 min)
   - Fill title, description, tags
   - Add thumbnail
   - Publish

7. **Upload LinkedIn** (10 min)
   - Native video upload
   - Write engaging post
   - Add hashtags

8. **Promote** (15 min)
   - Share on other platforms
   - Email to network
   - Engage with early comments

**Done! 🎉**

---

## 📚 FREE RESOURCES

### **Screen Recording:**
- OBS Studio: https://obsproject.com
- Loom (easy but watermark): https://loom.com

### **Video Editing:**
- DaVinci Resolve: https://blackmagicdesign.com
- Shotcut: https://shotcut.org
- OpenShot: https://openshot.org

### **Thumbnail Design:**
- Canva: https://canva.com
- Photopea (Photoshop alternative): https://photopea.com

### **Royalty-Free Music:**
- YouTube Audio Library: https://youtube.com/audiolibrary
- Pixabay Music: https://pixabay.com/music
- Free Music Archive: https://freemusicarchive.org

### **Royalty-Free Images:**
- Unsplash: https://unsplash.com
- Pexels: https://pexels.com
- Pixabay: https://pixabay.com

### **Captions:**
- YouTube Auto-Captions (free, auto)
- Rev.com (paid, accurate): $1.25/min

### **Learning:**
- YouTube: "OBS Studio tutorial for beginners"
- YouTube: "DaVinci Resolve basics"
- YouTube: "How to grow on LinkedIn"

---

## 🎯 FINAL CHECKLIST

Before you record your first video:

- [ ] OBS installed and tested
- [ ] Audio levels checked (green/yellow)
- [ ] Demo examples prepared
- [ ] Script practiced (3x)
- [ ] Quiet environment
- [ ] Phone silenced
- [ ] Water nearby
- [ ] Energy high
- [ ] Let's do this! 🚀

---

**Remember: Your first video will feel awkward. That's normal.**

**But published and imperfect > perfect and never released.**

**Ship it and improve! 💎**

---

**Ready to film? Go to DAY_1_TO_7_CHECKLIST.md and start Day 3! 🎬**
