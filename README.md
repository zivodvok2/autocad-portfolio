# AutoCAD Portfolio — Vercel Deployment Guide

---

## Step 1 — Build the folder structure on your computer

Create a folder called `autocad-portfolio` anywhere (e.g. Desktop).
Inside it, recreate this exact structure by copying files from your Downloads folder:

```
autocad-portfolio/
├── index.html          ← provided
├── vercel.json         ← provided
│
├── 2d/
│   ├── 1.0.png / 1.0.pdf / 1.0.dwg
│   ├── 2.0.png / 2.0.pdf / 2.0.dwg
│   ├── ... (3–7 same pattern)
│   ├── 8.png   / 8.0.pdf / 8.0.dwg     ← image is "8.png" not "8.0.png"
│   ├── 9.jpg   / 9.pdf   / 9.dwg        ← all three have no ".0"
│   ├── 10.0.PNG / 10.0.pdf / 10.0.dwg  ← uppercase PNG extension
│   ├── 11.0.png / 11.0.pdf / 11.0.dwg
│   ├── 12.jpg  / 12.0.pdf / 12.0.dwg
│   ├── 13.0.png through 16.0.png (+ .pdf + .dwg)
│   ├── 17.png  / 17.0.pdf / 17.0.dwg
│   ├── 18.0.png through 20.0.png (+ .pdf + .dwg)
│   ├── 21.jpg  / 21.0.pdf / 21.0.dwg
│   ├── 22.0.png through 24.0.png (+ .pdf + .dwg)
│   ├── 25.png  / 25.pdf  / 25.0.dwg
│   ├── 26.0.png / 26.0.pdf / 26.0.dwg
│   ├── 27.png  / 27.0.pdf / 27.0.dwg
│   ├── 28.png  / 28.0.pdf / 28.0.dwg
│   ├── 29.png  / 29.0.pdf / 29.dwg
│   └── 30.png  / 30.0.pdf / 30.dwg
│
├── 3d/
│   ├── 1.png  / 1.0.pdf / 1.0.dwg      ← "1.png" not "1.0.png"
│   ├── 2.png  / 2.0.pdf / 2.0.dwg      ← "2.png" not "2.0.png"
│   ├── 3.0.png through 6.0.png (+ .pdf + .dwg)
│   ├── 7.png  / 7.0.pdf / 7.0.dwg      ← "7.png" not "7.0.png"
│   └── 8.0.png through 20.0.png (+ .pdf + .dwg)
│
└── projects/
    ├── doorbell/
    │   ├── circuit.png
    │   └── circuit.dwg
    ├── elevation/
    │   ├── 2-front elevation.jpg        ← keep exact name with spaces
    │   ├── 3- East elevation.jpg
    │   ├── 4- east west section.jpg
    │   ├── front elevation.dwg
    │   ├── East elevation.dwg
    │   └── east west section view.dwg
    ├── floorplan/
    │   ├── 1-floor plan.png
    │   └── Floor Plan.dwg
    ├── foundation/
    │   ├── foundation plan.png
    │   └── foundation plan.dwg
    └── stair/
        ├── 5-stair top plan.jpg
        ├── 6-stair front section.jpg
        └── stairs.dwg
```

> Keep filenames EXACTLY as shown — spaces, capitalisation, and `.0` where it appears. The site is coded to match these exact names. No renaming needed.

---

## Step 2 — Copy files using PowerShell (one script, does everything)

Open PowerShell and paste this:

```powershell
$src = "C:\Users\user\Downloads\60-AutoCAD-2D-3D-Drawings-and-Practical-Projects-master\60-AutoCAD-2D-3D-Drawings-and-Practical-Projects-master\Data files"
$dst = "$env:USERPROFILE\Desktop\autocad-portfolio"

New-Item -ItemType Directory -Force -Path "$dst\2d","$dst\3d",
  "$dst\projects\doorbell","$dst\projects\elevation",
  "$dst\projects\floorplan","$dst\projects\foundation","$dst\projects\stair"

Copy-Item "$src\2D\30 2D IMG\*"              "$dst\2d\"                  -Exclude Thumbs.db
Copy-Item "$src\2D\30 2D PDF\*"              "$dst\2d\"                  -Exclude Thumbs.db
Copy-Item "$src\2D\30 2D DWG\*"              "$dst\2d\"                  -Exclude Thumbs.db
Copy-Item "$src\3D\20 3D IMG\*"              "$dst\3d\"                  -Exclude Thumbs.db
Copy-Item "$src\3D\20 3D PDF\*"              "$dst\3d\"                  -Exclude Thumbs.db
Copy-Item "$src\3D\20 3D DWG\*"              "$dst\3d\"                  -Exclude Thumbs.db
Copy-Item "$src\Projects\Door bell circuit\*"    "$dst\projects\doorbell\"   -Exclude Thumbs.db
Copy-Item "$src\Projects\Elevation and section\*" "$dst\projects\elevation\" -Exclude Thumbs.db
Copy-Item "$src\Projects\Floor plan\*"           "$dst\projects\floorplan\"  -Exclude Thumbs.db
Copy-Item "$src\Projects\Foundation plan\*"      "$dst\projects\foundation\" -Exclude Thumbs.db
Copy-Item "$src\Projects\Stair plan\*"           "$dst\projects\stair\"      -Exclude Thumbs.db

Write-Host "Done! Files copied to $dst"
```

Then manually copy `index.html` and `vercel.json` into the `autocad-portfolio` folder.

---

## Step 3 — Deploy to Vercel

### Easiest: Drag & Drop (no install needed)
1. Go to [vercel.com](https://vercel.com) → sign up free
2. Click **Add New Project** → drag your `autocad-portfolio` folder into the browser
3. Framework Preset: **Other** → click **Deploy**

### Via CLI
```bash
npm i -g vercel
cd %USERPROFILE%\Desktop\autocad-portfolio
vercel --prod
```

### Via GitHub
1. Push the folder to a GitHub repo
2. Import on vercel.com → Framework: **Other**, Output Dir: `.`

---

## Notes
- No PDF files exist in the projects — the site handles this automatically (no PDF button shown)
- Elevation and Stair projects show multiple images as a clickable thumbnail strip in the modal
- Files with spaces in names work fine on Vercel
