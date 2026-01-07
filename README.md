# Snake Bank PWA 🐍💰

Play Snake, Earn Real Money - Banking Simulation Game

## Features
- ✅ Progressive Web App (PWA) - Install on any device
- ✅ Works offline
- ✅ Deposit system with instant bonuses
- ✅ 30-day withdrawal cycle
- ✅ ₦830,000 monthly distribution pool
- ✅ First-come, first-serve withdrawals

## Deploy to Vercel

### Option 1: Vercel CLI (Fastest)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd snake-bank-pwa
vercel --prod
```

### Option 2: Vercel Dashboard
1. Go to https://vercel.com
2. Click "Add New" → "Project"
3. Import this folder
4. Click "Deploy"

### Option 3: GitHub Integration
1. Push this folder to GitHub
2. Connect repo to Vercel
3. Auto-deploys on every push

## Install as PWA

Once deployed, users can:

### On Android/Chrome:
1. Visit the Vercel URL
2. Tap menu (⋮)
3. Tap "Install app" or "Add to Home Screen"

### On iOS/Safari:
1. Visit the Vercel URL
2. Tap Share button
3. Tap "Add to Home Screen"

## Files
- `index.html` - Main app
- `manifest.json` - PWA configuration
- `sw.js` - Service worker (offline support)
- `icon-512.png` - App icon (512x512)
- `icon-192.png` - App icon (192x192)
- `vercel.json` - Vercel configuration

## Local Testing
```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## PWA Features
- 📱 Installable on mobile/desktop
- 🔌 Works offline
- 🎨 Custom app icon & splash screen
- ⚡ Fast loading
- 🔔 Can add push notifications later
