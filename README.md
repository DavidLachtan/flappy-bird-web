<div align="center">

# Flappy Bird — Web Version

### A browser port of the classic Flappy Bird game, made with HTML, CSS and JavaScript.

[![Play Now](https://img.shields.io/badge/▶%20Play%20Now-24a540?style=for-the-badge)](https://davidlachtan.github.io/flappy-bird-web/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge)](LICENSE)

**Play here: [davidlachtan.github.io/flappy-bird-web](https://davidlachtan.github.io/flappy-bird-web/)**

</div>

---

## About

This is the web version of my original **[Flappy Bird](https://github.com/DavidLachtan/Flappy-bird)** game, which was made in Python with Pygame.

It runs fully in your browser. There is nothing to install. The physics, speed, scoring and look are the same as the Python version.

## Features

- 🐤 Custom-drawn, animated bird
- 🟢 Randomly generated pipes
- 🎯 Score tracking
- 🏆 High score saved in your browser (`localStorage`)
- ⏱️ 0.7-second restart cooldown
- 🌤️ Colorful background and scenery
- 🎮 Keyboard, mouse and touch controls
- 📱 Works on desktop and mobile
- 🖥️ Fills almost the whole screen and keeps the 4:3 game ratio
- ⚡ Lightweight: one single HTML file, no build steps

## Controls

| Key / Action | What it does |
|---|---|
| `SPACE` or `↑` | Start / Fly / Restart |
| Click or Tap | Start / Fly / Restart |

## Play Locally

**Option 1: open the file**

Download `index.html` and open it in any modern browser.

**Option 2: run a local server**

```bash
git clone https://github.com/DavidLachtan/flappy-bird-web.git
cd flappy-bird-web
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

## Differences from the Python Version

| Python + Pygame version | Web version |
|---|---|
| Needs Python 3.11+ and Pygame | Needs only a browser |
| High score saved in `highscore.json` | High score saved in browser `localStorage` |
| `ESC` closes the game | `ESC` does nothing (close the tab instead) |
| Start / Fly / Restart with `SPACE` | `SPACE`, `↑`, click or tap |

## Project Structure

```text
flappy-bird-web/
│
├── index.html      # The full game: HTML, CSS and JavaScript
├── README.md
└── LICENSE
```

## Original Repo

The original Python + Pygame version is here:

**[github.com/DavidLachtan/Flappy-bird](https://github.com/DavidLachtan/Flappy-bird)**

## Built With

- [HTML5 Canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) – Draws the game
- [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) – Styles the page
- [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) – Game logic and physics
- [GitHub Pages](https://pages.github.com/) – Hosts the game

## Author

**David_Lachtan**

- GitHub: [@DavidLachtan](https://github.com/DavidLachtan)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

### Enjoy the game!

**If you like this project, consider giving it a star on GitHub.**

</div>
