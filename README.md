# 🏨 Rorjan Restaurant & Hotel — Website

A multi-page hotel website with an integrated AI concierge agent (Zara).  
**Fully static — deploys to GitHub Pages for free, no server needed.**

---

## 📁 Project Structure

```
rorjan-hotel/
│
├── index.html          ← Homepage
├── rooms.html          ← Rooms & Suites page
├── contact.html        ← Contact & Reviews page
├── .nojekyll           ← Required for GitHub Pages
│
└── static/
    ├── style.css       ← Shared styles
    └── agent.js        ← Zara AI Agent (Groq API)
```

---

## 🚀 Deploy to GitHub Pages (Free — No Credit Card)

### Step 1: Create a GitHub Repository
1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click the **+** icon → **New repository**
3. Name it: `rorjan-hotel` (or any name you like)
4. Set it to **Public**
5. Click **Create repository**

### Step 2: Upload Your Files
**Option A — Via GitHub website (easiest):**
1. On your new repo page, click **uploading an existing file**
2. Drag and drop ALL files AND the `static/` folder
3. Click **Commit changes**

**Option B — Via Git (if you have it installed):**
```bash
cd rorjan-hotel
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/rorjan-hotel.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click **Settings** tab
3. Scroll to **Pages** in the left sidebar
4. Under **Source**, select **Deploy from a branch**
5. Set Branch to **main** and folder to **/ (root)**
6. Click **Save**

### Step 4: Your Website is Live! 🎉
After 1–2 minutes, your site will be at:
```
https://YOUR_USERNAME.github.io/rorjan-hotel/
```

---

## 🤖 AI Agent — Zara

Zara runs **100% in the browser** — no server required.

- Calls the **Groq API** directly from JavaScript
- Uses model: `llama-3.1-8b-instant` (fast & free)
- Stores bookings, orders, complaints, reviews in **browser localStorage**

### What Zara can do:
- 🛏️ **Book rooms** — collects details, generates booking reference (RRH-XXXX)
- 🍽️ **Take food orders** — processes menu orders, gives order ID (ORD-XXXX)
- 📢 **Handle complaints** — logs issues, gives reference (CMP-XXXX)
- ⭐ **Record reviews** — thanks guests and logs feedback
- 🗺️ **Local guide** — Mardan attractions, Takht-i-Bahi, etc.
- 🧾 **Checkout/bill help** — calculates costs based on stay

### Data Storage
Since this is a static site, all form/chat data saves to **browser localStorage**:
- Bookings → `rorjan_bookings`
- Orders → `rorjan_orders`
- Complaints → `rorjan_complaints`
- Reviews → `rorjan_reviews`
- Contacts → `rorjan_contacts`
- AI conversations → `rorjan_interactions`

> To view saved data in browser: Open **DevTools (F12)** → **Application** → **Local Storage**

---

## 🏨 Hotel Info

- **Name:** Rorjan Restaurant & Hotel
- **Location:** Mardan, KPK, Pakistan
- **Phone:** +92 349 9373126
- **Email:** alizeeshanse@gmail.com

---

## 📝 Notes

- The Groq API key is a **free-tier client-side key** — it is safe to include in a public static site
- No backend, no database, no server costs — everything is free
- The `.nojekyll` file tells GitHub Pages not to process files with Jekyll
