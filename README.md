# 💕 Ask Her Out — The Website She Can't Say No To!

A fun, animated website to ask your crush on a date. The **No button runs away** every time she tries to click it — so she *has* to say **Yes**! 🎉

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## ✨ Features

- 🌸 Beautiful animated card with floating hearts background
- 🏃‍♂️ **Escaping No button** — moves away on hover/click, gets smaller each time
- 📈 **Yes button grows bigger** with every failed No attempt
- 🎊 **Celebration screen** with confetti, dancing bunny & party GIFs on clicking Yes
- 📱 Fully responsive — works on desktop & mobile
- 🎯 **Easy to customize** — just change one variable to use any name

## 🚀 How to Use

### 1. Customize the Name

Open `index.html` and find this line near the top of the `<script>` section:

```javascript
const CRUSH_NAME = "Megha";
```

Change `"Megha"` to your crush's name. That's it — all text updates automatically!

### 2. Customize the Images (Optional)

Replace the images in the `images/` folder:
- `couple.avif` — The main image on the card
- `dancing-bunny.gif` — Dancing celebration GIF
- `party-confetti.gif` — Party/confetti celebration GIF

### 3. Preview Locally

Just open `index.html` in your browser:

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

## 🌐 How to Host on GitHub Pages (Free!)

### Step 1: Create a GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Name it something like `ask-her-out` (or anything you like)
3. Set it to **Public** (required for free GitHub Pages)
4. Click **Create repository**

### Step 2: Push Your Code

```bash
cd ask-her-out
git remote add origin https://github.com/YOUR_USERNAME/ask-her-out.git
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → **Pages** (in the left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Choose **main** branch and **/ (root)** folder
5. Click **Save**

### Step 4: Share the Link! 💌

After a minute or two, your site will be live at:

```
https://YOUR_USERNAME.github.io/ask-her-out/
```

Send this link to your crush and wait for the magic! 🪄✨

## 📁 Project Structure

```
ask-her-out/
├── index.html          # Main website
├── images/
│   ├── couple.avif     # Card image
│   ├── dancing-bunny.gif   # Celebration dancing GIF
│   └── party-confetti.gif  # Celebration confetti GIF
└── README.md
```

## 🍀 Good Luck!

May the odds be ever in your favor! 💘

---

*Made with ❤️ and a little bit of mischief*
