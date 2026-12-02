# 🔢 Rolling Year Counter

A smooth, odometer-style year animation for reels, YouTube intros and video edits. Enter two years, press play, and watch the digits roll from one to the other with motion blur, then land with a soft glow and an optional caption.

**🔗 Live demo:** https://somendra007.github.io/Rolling-year-counter/

Single HTML file. No install, no build step.

---

## ✨ Features

- **Real odometer motion:** the ones digit spins with the year, and higher digits only roll when the digit below passes 9 → 0, just like a mechanical counter
- **Vertical motion blur** that grows with speed and disappears as the digits slow down
- **Smooth ease-out:** fast start, gentle landing
- **Landing effect:** the year pops slightly and glows when it stops
- **Optional caption** (e.g. "62 years of journey") that fades in after landing, or shows from the start
- **Any range from 1000 to 9999**, forwards or backwards (countdowns work too)
- **Adjustable duration** of the animation
- **Record mode:** hides all controls, waits a few seconds so you can start your screen recorder, then plays automatically
- Optional **fullscreen** in record mode
- Clean black background, ready for video editing or screen blending
- Responsive: scales to any screen size, landscape or portrait

---

## 🎬 How to use

1. Open the [live demo](https://somendra007.github.io/rolling-year-counter/).
2. Set **From year**, **To year** and **Duration**.
3. (Optional) Add a caption text.
4. Click **Play** to preview.
5. For recording: set **Record delay**, click **Record mode**, start your screen recorder, and the animation plays after the delay.

---

## ⚙️ Settings

| Setting | What it does |
|---------|--------------|
| From year / To year | Start and end year (1000–9999) |
| Duration (sec) | How long the roll takes |
| Record delay (sec) | Wait time before playing in record mode |
| Text (optional) | Caption shown below the year |
| Text shuru se dikhao | Show the caption from the start instead of after landing |
| Record mode me fullscreen | Go fullscreen automatically in record mode |

---

## ⌨️ Shortcuts

| Action | Result |
|--------|--------|
| `H` | Hide / show the controls |
| `Esc` | Show the controls again |
| `Space` or click | Replay (in record mode) |
| Double-click | Show the controls again (in record mode) |
| Top-left corner ⚙ | Hidden button to bring the controls back |

---

## 🛠️ Tech stack

- HTML, CSS and JavaScript
- [jQuery](https://jquery.com/) 3.7.1 for the animation timing
- SVG Gaussian blur filters for motion blur
- [Bebas Neue](https://fonts.google.com/specimen/Bebas+Neue) font from Google Fonts

---

## 📁 Project structure

```
rolling-year-counter/
├── index.html   # The whole app
└── README.md
```

---

## 💡 Tips

- Use **OBS Studio** or any screen recorder to capture the animation.
- For best quality, record in fullscreen at 1080p or higher.
- On a black background, the clip can be layered over other video using a **Screen** blend mode in your editor.

---

Made with ❤️ by [somendra007](https://github.com/somendra007)
