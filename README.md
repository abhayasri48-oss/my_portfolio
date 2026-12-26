# A Bhavya sri — Personal Portfolio

A responsive personal portfolio website built with **HTML5**, **CSS3**, and **Vanilla JavaScript**, featuring a dark navy theme with purple and cyan highlights and a persistent Dark/Light mode toggle.

## About

- **Name:** A Bhavya sri
- **Role:** Student | Aspiring Software Developer
- **College:** Kuppam Engineering College
- **Degree:** B.Tech CSE (Artificial Intelligence & Machine Learning)
- **Current Year:** 2nd Year (Expected Graduation: 2029)
- **Skills:** C, Python
- **Email:** [abhayasri48@gmail.com](mailto:abhayasri48@gmail.com)
- **GitHub:** [github.com/abhayasri48-oss](https://github.com/abhayasri48-oss)
- **LinkedIn:** [linkedin.com/in/a-bhavya-sri-386274456](https://www.linkedin.com/in/a-bhavya-sri-386274456)

## Folder Structure

```text
A.Bhavya sri-Portfolio/
│
├── index.html                      # Main portfolio page
├── css/
│   └── style.css                   # Dark/Light theme, animations & responsive layout
├── js/
│   └── script.js                   # Interactivity, theme toggle, filters, modal & canvas
├── images/
│   ├── favicon.svg                 # Browser tab monogram icon
│   └── hero-abstract.svg           # Abstract purple/cyan neural network artwork
├── assets/
│   └── A-Bhavya-Sri-Profile.html   # Printable student profile summary card
└── README.md                       # Project documentation & deployment guide
```

## Key Features

- Premium dark navy theme with purple and cyan highlights
- Persistent **Dark / Light mode** toggle (`localStorage`)
- Sticky glassmorphic navbar with scroll progress bar, active section indicator, and mobile drawer menu
- Animated constellation background canvas (automatically respects `prefers-reduced-motion`)
- Hero section with animated typing roles, abstract artwork, and interactive `profile.py` / `profile.c` code switcher
- Animated core skill cards for **C** and **Python** with pointer spotlight glow and learning strip
- Authentic **Project Showcase** with working category filters (`All`, `Live`, `Upcoming`) and detail modal
- Animated vertical **Education Timeline**
- Contact section with one-click **Copy Email**, GitHub & LinkedIn links, and validated email-draft form
- Printable student profile summary page in `assets/`
- Fully responsive across mobile, tablet, and desktop screens

## How to Preview Locally

### Option 1: Open directly in a browser
1. Open the `A.Bhavya sri-Portfolio` folder.
2. Double-click `index.html` to launch it in Chrome, Edge, Firefox, or Brave.

### Option 2: VS Code / Antigravity Live Server (recommended)
1. Install the **Live Server** extension.
2. Right-click `index.html` → **Open with Live Server**.

### Option 3: Python local server
Run this inside the `A.Bhavya sri-Portfolio` folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

## GitHub Setup & GitHub Pages Deployment

1. **Create a new GitHub repository**
   - Sign in to GitHub: https://github.com/abhayasri48-oss
   - Click **New repository** (e.g., `portfolio` or `abhayasri48-oss.github.io`).
   - Keep it **Public** and leave "Initialize with README" unchecked.

2. **Initialize Git and push the project**
   Open a terminal inside the `A.Bhavya sri-Portfolio` folder and run:

   ```bash
   git init
   git add .
   git commit -m "Initial commit: Personal portfolio website"
   git branch -M main
   git remote add origin https://github.com/abhayasri48-oss/portfolio.git
   git push -u origin main
   ```

   *(Replace `portfolio.git` if you named your repository differently.)*

3. **Enable GitHub Pages**
   - Go to your repository on GitHub → **Settings** → **Pages**.
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
   - Wait 1–2 minutes and refresh the page to see your live link:
     `https://abhayasri48-oss.github.io/portfolio/`

## Future Customization Tips

- **Add real projects:** Edit the `projects-grid` section in `index.html` to replace the upcoming cards with your real C and Python repositories.
- **Add your resume PDF:** Place your PDF file in `assets/` and update the link inside the About section of `index.html`.
- **Add a profile photo:** Save an image in `images/` and swap `images/hero-abstract.svg` if you want a personal photo later.

## License

Created for **A Bhavya sri**. Feel free to customize and expand it as your skills and projects grow.
