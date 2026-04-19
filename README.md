# 🏋️ FitCore AI — 90-Day Body Recomposition Tracker

> The market's best AI-powered fitness PWA. Claude AI coach, Indian food database, progressive overload auto-suggestions, offline support, and full mobile installation.

![FitCore AI](https://placehold.co/800x400/0d1117/f97316?text=FitCore+AI+—+90+Day+Recomp)

---

## ✨ Features

| Feature | Details |
|--------|---------|
| 🤖 **Claude AI Coach** | Personalized advice using your actual logs, goals & profile |
| 🍛 **Indian Food DB** | 16 preset foods (eggs, chicken, rice, dal, roti, PB, paneer...) |
| 💪 **Progressive Overload** | Auto-suggests next weight based on phase & personal records |
| 📊 **3 Live Charts** | Weight, Strength (OHP/Bench/Curl), Body measurements |
| 📏 **Recomp Score** | Single 0-100 score combining fat loss + muscle gain progress |
| 📱 **Mobile PWA** | Installable on Android & iOS — works fully offline |
| 💾 **Local Storage** | All data stays on your device — 100% private |
| 📤 **Export/Import** | JSON backup and restore |
| 🔄 **Phase-Aware** | Auto-detects Phase 1/2/3 (weeks 1-4 / 5-8 / 9-12) |
| ₹ **Budget Tracking** | Tracks ₹ per meal vs 90-day food budget |

---

## 🚀 Deploy to GitHub Pages (Step-by-Step)

### Prerequisites
- A GitHub account (free at github.com)
- Git installed on your computer (or use GitHub Desktop)

### Step 1: Create a GitHub Repository

```bash
# Option A: Using GitHub CLI
gh repo create fitcore-ai --public

# Option B: Manual
# Go to github.com → New Repository → Name: "fitcore-ai" → Public → Create
```

### Step 2: Upload the Files

```bash
# Clone the empty repo
git clone https://github.com/YOUR_USERNAME/fitcore-ai.git
cd fitcore-ai

# Copy these 4 files into the folder:
# - index.html
# - manifest.json
# - sw.js
# - README.md

# Push to GitHub
git add .
git commit -m "🏋️ Initial FitCore AI deploy"
git push origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**: Select **Deploy from a branch**
4. Under **Branch**: Select **main** → **/root** → Click **Save**
5. Wait 2-3 minutes → Your app is live at:

```
https://YOUR_USERNAME.github.io/fitcore-ai/
```

### Step 4: Test It

Open the URL in your browser → You should see the FitCore AI onboarding screen.

---

## 📱 Install on Mobile Phone

### Android (Chrome)
1. Open `https://YOUR_USERNAME.github.io/fitcore-ai/` in Chrome
2. Tap the **three-dot menu** (⋮) → **Add to Home Screen**
3. Or look for the **"📲 Install"** button in the app header
4. Tap **Install** → App appears on your home screen like a native app

### iPhone (Safari)
1. Open the URL in **Safari** (must use Safari, not Chrome)
2. Tap the **Share button** (□↑)
3. Scroll down → Tap **"Add to Home Screen"**
4. Tap **"Add"** → App installs on your home screen
5. Opens in full-screen with no browser UI

> **Note:** The app works offline after first load. Your data is saved permanently in your phone's local storage.

---

## 🤖 Setting Up Claude AI Coach

1. Visit [console.anthropic.com](https://console.anthropic.com)
2. Sign up for a free account
3. Go to **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-api03-...`)
5. In FitCore AI: **Profile tab** → **AI Settings** → Paste key → **Save**
6. Go to **AI Coach tab** → Start chatting!

The AI coach knows your:
- Full profile (weight, age, goals, budget)
- Problem areas (where to lose fat, where to gain muscle)
- Recent meal logs (last 3 days)
- Recent workouts
- Current phase and day number

---

## 📋 How to Use the App

### Day 1 — Setup
1. Open app → Complete onboarding (60 seconds)
2. Enter: name, age, height, weight, target weight
3. Select fat problem areas + muscle gain areas
4. Set food budget (₹3,500 for 90 days = ₹39/day)
5. Add Claude API key (optional but recommended)

### Every Day
1. **Meals tab** → Tap a food chip → Set quantity → "Log"
2. Watch protein & calorie rings fill up on Dashboard

### Mon / Wed / Fri
1. **Gym tab** → Today's workout auto-loads with suggested weights
2. Enter reps & weight for each set → Tap ✓ when done
3. Tap "Save Workout" → Progress tracked automatically

### Every Sunday
1. **Progress tab** → Log weekly check-in
2. Enter weight + body measurements (cm)
3. Enter strength benchmarks (OHP/Bench/Curl)
4. View your Recomp Score and charts

---

## 🗂️ File Structure

```
fitcore-ai/
├── index.html      # Complete app (HTML + CSS + JS, all in one file)
├── manifest.json   # PWA manifest (enables mobile install)
├── sw.js           # Service worker (offline support)
└── README.md       # This file
```

---

## 🏋️ The 90-Day Plan

### Workout Structure (Mon/Wed/Fri)

| Day | Focus | Key Lifts |
|-----|-------|-----------|
| Monday | Shoulders + Forearms | OHP, Lateral Raises, Barbell Curls, Wrist Curls |
| Wednesday | Chest + Forearms | Bench Press, Incline DB, Cable Flyes, Farmer's Carry |
| Friday | Shoulders Vol + Forearms | DB Shoulder Press, Dips, Zottman Curls, Plate Pinch |

### Progressive Overload Phases

| Phase | Weeks | Strategy |
|-------|-------|---------|
| Phase 1 | 1–4 | Foundation — baseline weights, learn form |
| Phase 2 | 5–8 | +5–10% weight on all lifts |
| Phase 3 | 9–12 | Peak — chase reps at Phase 2 weights (RPE 8-9) |

### Nutrition Targets

| Metric | Target | Why |
|--------|--------|-----|
| Protein | 130–140g/day | Muscle retention in calorie deficit |
| Calories | 2,100–2,200/day | Slight deficit for fat loss |
| Budget | ₹39/day | Achievable on eggs, chicken, rice, PB |

---

## 🔒 Privacy

- **Zero data leaves your device** — all stored in browser localStorage
- Claude API calls are made directly from your browser to Anthropic (no middleman)
- Your API key is stored locally, never transmitted to any third party
- Export your data anytime as JSON → import it back anywhere

---

## 🛠️ Customization

To customize the app, edit `index.html`:

**Add foods to the database** (find `const FOODS` array):
```javascript
{id:'whey2',name:'Mass Gainer',unit:'scoop',prot:30,kcal:400,fat:5,carb:80,cost:60},
```

**Change workout plan** (find `const WORKOUTS` object):
```javascript
// Change Phase 1 starting weight for OHP:
{name:'Barbell Overhead Press',sets:4,reps:6,p1w:25,...}  // was 20kg
```

**Change color theme** (find `:root` CSS variables):
```css
--accent: #22c55e;  /* Change orange to green */
```

---

## 📞 Expected Results (90 days)

Based on the plan with consistent execution:
- **Weight**: -2 to -3 kg (fat loss while preserving muscle)
- **Waist**: -3 to -5 cm reduction
- **Shoulders**: +1 to +2 cm circumference
- **Forearms**: +0.5 to +1 cm circumference
- **OHP**: +5 kg strength gain
- **Bench**: +10 kg strength gain
- **Cost**: ~₹3,300 total food supplement

---

Built for champions. Track everything. Miss nothing. 🔥
