# IronLog — iOS / Android PWA Package (EN & ગુજરાતી)

Self-contained, **100% offline-ready** Progressive Web App with your **12-Week Gym Plan**, **3D Exercise Form Guide**, **DO's & DON'Ts**, **English / Gujarati (`EN | ગુજ`)** toggle, live workout logger, timers, PR board, and JSON backup.

## Files Included
- `index.html` — Complete standalone app with embedded 3D WebP renders + SVG form diagrams
- `styles.css` — Zero-CDN stylesheet with iOS safe-area insets & automatic dark/light mode
- `manifest.json` — Web App Manifest for Home Screen installation
- `sw.js` — Offline-first Service Worker (works in the gym with zero internet!)
- `icons/` — Crisp iOS `apple-touch-icon.png` (180×180), `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, and `icon.svg`

---

## iPhone (iOS) પર App તરીકે કેવી રીતે ઇન્સ્ટોલ કરવું (3 સરળ સ્ટેપ)

### Step 1: આ ફોલ્ડરને મફત HTTPS પર અપલોડ કરો
આમાંથી કોઈપણ એક સરળ રીત વાપરો:
- **Netlify Drop (સૌથી સરળ — 30 સેકન્ડ):**
  1. [app.netlify.com/drop](https://app.netlify.com/drop) ખોલો.
  2. `ironlog-pwa` ફોલ્ડરને drag & drop કરો.
  3. તમને તરત એક `https://....netlify.app` લિંક મળી જશે.
- **GitHub Pages (Free Forever):**
  1. GitHub પર નવી repo બનાવો અને આ બધી files upload કરો.
  2. `Settings → Pages → Branch: main → Save`.
- **Cloudflare Pages:**
  1. Upload `ironlog-pwa` folder / zip and deploy.

### Step 2: iPhone માં Safari થી ખોલો
- એ `https://...` લિંક તમારા iPhone માં **Safari** બ્રાઉઝરમાં ખોલો.

### Step 3: Home Screen પર Add કરો
1. Safari માં નીચે **Share (`↑`)** બટન દબાવો.
2. નીચે સ્ક્રોલ કરીને **`Add to Home Screen`** પસંદ કરો.
3. ઉપર **`Add`** દબાવો.
4. તમારા iPhone પર **IronLog** નો icon આવી જશે — ખોલતાં જ real full-screen app ની જેમ **offline પણ** ચાલશે!

---

## Backup Tip
- **History → Export JSON** થી તમારા workout data નો backup લઈ શકો છો.
- **History → Import JSON** થી ગમે ત્યારે restore કરી શકો છો.
