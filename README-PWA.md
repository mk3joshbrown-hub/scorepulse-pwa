# 📱 ScorePulse PWA - Complete Conversion Guide

## v1.8.1 - Longer Activity Log

The Stats Activity Log shows the latest 50 changes, regardless of the selected
period.

## v1.8.0 - New period insights

The Stats view now shows the highest and lowest net points recorded on a single
day and the counter contributing the most net points within the selected period.
These insights follow the existing charts' scoring rules and exclude manual
score adjustments.

## v1.7.18 - Opening score and manual adjustments

The first manual total is now treated as an opening balance instead of earned
activity. Existing data with a manual total before any counter activity is
migrated automatically. Later manual score corrections remain visible in the
activity log and score trajectory, but no longer distort earned/spent summaries
or activity charts.

## v1.7.17 - PWA Only

ScorePulse is now maintained only as an installable web app. The separate native
Android project and its packaging tools have been removed. Android users can
still install ScorePulse from their browser and use it offline.

## v1.7.16 - Installable App (No New Tab Per Launch)

Chrome on Android only installs a PWA as a real app when the manifest has PNG icons
(192×192 and 512×512). ScorePulse previously had only inline SVG icons, so Chrome fell back to
a home-screen shortcut that opens a new browser tab on every tap.

- Added `icon-192.png`, `icon-512.png` and `icon-maskable-512.png` (upload these with the other files).
- Manifest now has an `id` and `launch_handler` (`navigate-existing`) so launches reuse the open app window.
- Removed the unused `share_target` (no handler existed, so sharing would have failed).
- Removed code that suppressed Chrome's install prompt.
- If ScorePulse is open in more than one tab, each tab now picks up the latest saved data, so an
  older tab can't overwrite newer changes.

**To switch over:** delete the old home-screen shortcut (*not* the site data), open the site in Chrome,
then use the menu → **Install app** (or **Add to home screen → Install**). Your data is kept because it
lives in the browser's storage for the site.

## v1.7.15 - Safer Marker Deletion

Markers can no longer be removed by a single accidental tap. Deleting a marker from the
Markers list (✕) or the Activity Log (bin icon) now arms the button as **Delete?** on the
first tap; a second tap on the same button (at least 0.6 seconds later, within 4 seconds)
confirms. An accidental double-tap is ignored. Both paths now share the same logic: the
marker and its Activity Log entry are removed together, the selected marker falls back to
the latest remaining one, and **Undo** is offered for 5 seconds. Taps and manual
adjustments still delete with a single tap plus Undo.

## v1.7.14 - Editable Activity Log

The Stats Activity Log now lists the latest 20 changes (regardless of the selected
period). Each entry has a delete button to correct mistaken key presses:

- **Counter tap:** the entry is removed and its taps are taken off the counter,
  with the score recalculated. If a later Marker or manual count edit reset that
  counter, only the points are reversed and the current count is left alone.
  Lifetime totals are also corrected when lifetime tracking is on.
- **Manual score adjustment:** the adjustment is reversed.
- **Marker:** the marker is removed; counters it reset are not restored.

Running scores on later entries are corrected, and Undo is available for 5 seconds.

## v1.7.13 - Faster updates for the installed app

App launches now load `index.html` from the network first (the cache is only
used offline), the service worker re-downloads files instead of re-caching
stale copies, and the app reloads itself once when a new version takes over.
After uploading, close and reopen the installed app once or twice; you no longer
need to reinstall or clear site data.

## v1.7.12 - Grouped Counter Stats

Counter Stats now shows cards inside the same groups as the Counters page.
Expanding or collapsing a group in either view applies to both, and each
group's launch setting (Remember, Always expanded, Always collapsed) still applies.

## v1.7.11 - Optional lifetime counter totals

Enable **Track lifetime count** in Add/Edit Counter to display a compact
`(lifetime total)` beside the card's Score. Tracking defaults to off.
On first enabling it, the editable lifetime total starts at the current count.
Plus, quick-add and minus taps update it while enabled, never below zero;
Undo restores it with the counter. Marker resets keep it intact, and manual
current-count edits do not change it. Editing the lifetime total does not
change the current count or total score.

Disabling tracking hides and pauses it while preserving its saved value;
re-enabling resumes from that value. Lifetime settings and totals persist
locally and in backup exports. Existing backups default to tracking off.

## v1.7.10 - Backup reminders

The banner shows the age of the last backup export: a green check under
7 elapsed days, an amber warning from 7 through exactly 14 days, and a red
warning above 14 days. No recorded backup shows an amber warning. Tap the
indicator to open Settings; its tooltip includes the exact export date.

The time is saved locally and included in backup JSON. It records when the
download was requested, not proof the browser saved the file. Failed exports
do not update it. Older backups without this field show "Never backed up";
restoring a backup retains its recorded date rather than marking it new.
Loading sample data or erasing data clears the reminder history. The status
refreshes each minute and when the app returns to the foreground.

## v1.7.9 - GitHub Pages launch fix

The installed app, shortcuts and offline cache use paths relative to the app
folder, supporting both domain-root and `/scorepulse-pwa/` hosting.

If an existing home-screen icon opens the domain root and returns 404:

1. Upload the updated `index.html`, `manifest.json` and `service-worker.js` and
   wait for GitHub Pages deployment to finish.
2. Open `https://[your-username].github.io/scorepulse-pwa/` directly in your
   phone's browser. Reload, then check **Settings > About** shows **v1.7.9**.
   The first visit may still use the old cache while the new worker installs.
3. Export a backup from **Settings > Data & Backups** before removing the old
   installation. Do not clear browser site data, which contains saved counters.
4. Remove the old home-screen shortcut (or uninstall the installed PWA), then
   install again from the full URL above. Restore the backup if needed.

If the icon still opens `https://mk3joshbrown-hub.github.io/`, publish the
[root redirect (V1.00)](./github-pages-root-redirect/index.html) as `index.html`
in the Pages publishing root of the separate `mk3joshbrown-hub.github.io`
repository. Do not replace the ScorePulse PWA's `index.html`. The redirect
keeps the existing app URL and does not change browser site data.

## v1.7.8 - Counter ordering controls

Open a counter's **Edit Counter** window to reorder it within its group. The
current position is shown, and the controls are unavailable while changing a
counter's group until that change is saved.

## v1.7.7 - Counter ordering

Use the up/down arrows on each counter to move it earlier or later within
its group (left to right, then top to bottom). The order is saved automatically
and included in backup exports. Counts, scores, and activity history are unchanged.

## v1.7.6 - Dark mode and Total Score

Toggle **Dark mode** at the top of **Settings > Appearance**. The banner
shows a larger **Total Score** and still supports score editing and Undo.

## v1.7.5 - Settings

The Settings tab now contains theme selection, backup export/restore and
confirmed sample-data/erase actions, manual score adjustment, and app
information/version history. The app version is shown in Settings only.

## v1.7.4 - Counter Stats

Open **Stats > Counter Stats** for compact count-over-time cards. The Stats
date filter applies to the trend and all five metrics, while **Current count**
always shows the live counter total. **Average per day** includes inactive
calendar days. **Busiest day** is the day with the most taps added, excluding
manual edits and resets; if tied, the most recent day is shown. On **All Time**,
the average starts at each counter's first recorded count change. Trends from
older logs are estimated because past resets and edits were not recorded.

## v1.7.3 - Group launch state

In New/Edit Group, **On App Launch** sets whether the group opens
**Always expanded**, **Always collapsed**, or **Remember last state**
(the default and previous behaviour). You can still expand/collapse any group
while using the app; the setting is reapplied on the next launch.

## v1.7.2 - Preset counter and group colours

In New/Edit Counter or Group, tap a named colour swatch from the preset palette
and save. Counter colours affect the top border; group colours affect the
outline and header accent. Choose **Default** to restore the original appearance.
Previously saved colours outside the palette appear as **Saved** and are kept
unless replaced. Earn/Consume buttons, badges, progress and scores retain their
original colours. Choices persist locally and in JSON backups; older backups
retain the default appearance.

## ✅ Your App is Now a PWA!

Your ScorePulse HTML app has been converted into a **Progressive Web App** with:

✅ **Full offline support** via Service Worker  
✅ **Installation to home screen** like a native app  
✅ **localStorage persistence** (your scores save)  
✅ **Automatic updates** in background  
✅ **Works on iOS & Android**  
✅ **No app store needed**  

---

## 📂 PWA Files Created

```
ScorePulse-PWA/
├── index.html              ← Your app (updated with PWA features)
├── manifest.json           ← App metadata (name, icons, etc.)
├── service-worker.js       ← Offline support & caching
└── README-PWA.md          ← This file
```

---

## 🚀 Quick Start: Deploy to Your Phone

### **Option 1: GitHub Pages (Easiest - Recommended)**

#### **Step 1: Create GitHub Account**
- Go to: https://github.com
- Sign up (free)

#### **Step 2: Create Repository**
1. Click "+" → "New repository"
2. Name: `scorepulse-pwa`
3. Click "Create repository"

#### **Step 3: Upload Files**
1. Click "Add file" → "Upload files"
2. Drag & drop all 3 files:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
3. Commit changes

#### **Step 4: Enable GitHub Pages**
1. Go to Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: `main` / `root`
4. Save

#### **Step 5: Access from Phone**
1. Your app is at: `https://[your-username].github.io/scorepulse-pwa/`
2. Open in phone browser
3. Browser shows "Install" button
4. Tap → App installs to home screen!

**✅ Done! Your PWA is live!**

---

### **Option 2: Local Server (Offline Testing)**

If you want to test locally on your PC before deploying:

#### **Windows PowerShell:**
```powershell
cd C:\Dev\ScorePulse-PWA
python -m http.server 8000
# Visit: http://localhost:8000
```

#### **On Your Phone (Same WiFi):**
1. Find your PC's IP address:
   ```powershell
   ipconfig
   # Look for "IPv4 Address" (e.g., 192.168.1.100)
   ```
2. On phone browser, visit: `http://192.168.1.100:8000`
3. App loads locally!

**Note:** Offline features require HTTPS on real deployment. HTTP works for local testing.

---

### **Option 3: Netlify (Free Hosting)**

#### **Quick Setup:**
1. Go to: https://netlify.com
2. Sign up with GitHub
3. Click "Add new site" → "Deploy manually"
4. Drag & drop all 3 files
5. Get automatic URL in seconds

**✅ Your PWA is instantly live!**

---

### **Option 4: Vercel (Free Hosting)**

#### **Quick Setup:**
1. Go to: https://vercel.com
2. Sign up with GitHub
3. Click "New project" → "Import from Git"
4. Connect GitHub → Select `scorepulse-pwa`
5. Deploy automatically

**✅ Your PWA is live!**

---

## 📱 How Users Install Your App

### **On Android Phone:**

1. **Open Browser**
   - Chrome, Firefox, Edge, Brave, etc.

2. **Visit Your PWA URL**
   - GitHub Pages: `https://[username].github.io/scorepulse-pwa/`
   - Netlify/Vercel: Your deployed URL

3. **Browser Shows "Install" Button**
   - Android Chrome: 3-dot menu → "Install app"
   - Some browsers: "Add to home screen" prompt

4. **Tap Install**
   - App icon appears on home screen
   - Launches like native app

5. **Use Like Normal App**
   - Scores save with localStorage ✅
   - Works offline ✅
   - Updates automatically ✅

### **On iPhone:**

1. Open in Safari
2. Tap Share button
3. "Add to Home Screen"
4. App installs like Android

---

## ✨ What Works in Your PWA

### **Full Features:**
✅ Create counters  
✅ Track scores  
✅ Save data with localStorage  
✅ Dark theme  
✅ All buttons & features  
✅ Import/export JSON  

### **PWA Features:**
✅ Install to home screen  
✅ Works offline  
✅ App icon  
✅ Standalone mode (no browser UI)  
✅ Auto-updates  
✅ Works on iOS & Android  

---

## 🔧 Customization (Optional)

### **Change App Name:**
Edit `manifest.json`:
```json
"name": "My Custom Score App",
"short_name": "MyScore",
```

### **Change App Colors:**
Edit `manifest.json`:
```json
"theme_color": "#3b82f6",           ← Status bar color
"background_color": "#0b1120",      ← Splash screen color
```

### **Change App Description:**
Edit `manifest.json`:
```json
"description": "My awesome scoring app",
```

### **Custom Icons:**
Replace SVG icons in `manifest.json` with your own PNG files (192x192 and 512x512).

---

## 🧪 Testing Your PWA

### **Test Offline Mode:**
1. Install PWA on phone
2. Turn on Airplane mode
3. Open app
4. **Should work perfectly offline!** ✅

### **Test localStorage:**
1. Create some scores
2. Close app completely
3. Reopen app
4. **Data still there!** ✅

### **Test Installation:**
1. First visit shows "Install" prompt
2. After installing, launches from home screen
3. No browser address bar visible

---

## 📊 Deployment Comparison

| Platform | Setup Time | Cost | Features | Recommended |
|----------|-----------|------|----------|------------|
| **GitHub Pages** | 5 min | Free | Simple, works great | ✅ BEST |
| **Netlify** | 2 min | Free | Drag & drop, easy | ✅ EASIEST |
| **Vercel** | 5 min | Free | Fast, great UI | ✅ BEST PERF |
| **Local Server** | 1 min | Free | Testing only, no offline | ⚠️ Local only |

**Recommendation:** Use **GitHub Pages** or **Netlify** for free hosting with great performance.

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| "No install button" | Ensure HTTPS (GitHub Pages, Netlify use HTTPS) |
| "App not working offline" | Service Worker needs HTTPS to register |
| "localStorage not working" | Check browser console for errors |
| "Can't find manifest" | Ensure `manifest.json` is in root directory |
| "Icon not showing" | Check manifest.json icons are accessible |

---

## 📋 Checklist Before Sharing

- [ ] PWA deployed to URL (GitHub Pages, Netlify, etc.)
- [ ] Tested on Android phone browser
- [ ] Install button appears
- [ ] Can install to home screen
- [ ] App launches offline
- [ ] localStorage working (scores persist)
- [ ] All features working

---

## 🎁 Ready to Deploy!

### **In 5 Minutes:**
1. Create GitHub account
2. Create repository
3. Upload 3 files
4. Enable GitHub Pages
5. Share URL with friends!

### **Your URL will be:**
```
https://[your-github-username].github.io/scorepulse-pwa/
```

### **Friends Can:**
1. Visit your URL
2. Tap "Install"
3. App appears on home screen
4. Use completely offline!

---

## 📱 Installation Links to Share

Once deployed, share this with friends:

```
📱 Install ScorePulse PWA:
https://[your-github-username].github.io/scorepulse-pwa/

Then tap:
1. 3-dot menu (Android Chrome)
2. "Install app" or "Add to Home Screen"
3. App installs instantly!

Works offline, saves scores locally.
```

---

## 🚀 Next Steps

1. ✅ Choose hosting (GitHub Pages recommended)
2. ✅ Deploy your PWA
3. ✅ Test on your phone
4. ✅ Share URL with friends
5. ✅ Watch them install your app!

---

## 📚 Learn More

- **PWA Docs:** https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps
- **Service Worker:** https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
- **manifest.json:** https://developer.mozilla.org/en-US/docs/Web/Manifest
- **GitHub Pages:** https://pages.github.com/

---

## 💡 Pro Tips

1. **Share as QR Code** - Use QR code generator for your PWA URL
2. **Short URL** - Use bit.ly or similar to shorten your GitHub Pages URL
3. **Update Easily** - Just push new files to GitHub, automatic deployment
4. **Monitor Users** - GitHub shows traffic stats
5. **Add Favicon** - Already included in your HTML ✓

---

**🎉 Your PWA is ready to share with the world!**

Go deploy it now! 🚀
