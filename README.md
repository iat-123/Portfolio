# Tran Van Tai | AI Engineer Portfolio

Personal portfolio: AI agent projects (FIN-02 fraud-detection agent, Facebook post publishing agent), game projects built with Unreal Engine 5 and C++, skills and contact details.

Live site: https://iat-123.github.io/Portfolio/

## Structure

```
index.html            single-page site (HTML, CSS and a little JS in one file)
TranVanTai_CV.pdf     CV linked from the "Download CV" button
images/
  avatar.jpeg         profile photo
  og-preview.png      1200x630 image used when the link is shared
  fin02-*.png         FIN-02 screenshots and architecture diagram
  code/               code screenshots for the Unreal Engine showcase
```

## Run locally

No build step. Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

then visit http://localhost:8000.

## Deploy

GitHub Pages serves the `main` branch from the repository root. Changes go through pull requests into `main`.
