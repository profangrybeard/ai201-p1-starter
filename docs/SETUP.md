# Setup: from nothing to a live URL

Do these in order. Each step ends with a check. If a check fails, stop and bring the error message to class.

## 1. Install the tools

- **VS Code:** https://code.visualstudio.com/
- **Node.js**, the LTS version (22 or newer): https://nodejs.org/
- **Git.** Mac: open Terminal and type `git --version`. If it asks to install the command line developer tools, say yes. Windows: install Git for Windows, which includes Git Bash: https://git-scm.com/downloads

Check: open a terminal in VS Code (Terminal, New Terminal) and run these two lines. Each one prints a version number.

```
node -v
git --version
```

## 2. Make your own copy of this starter

On GitHub, at the top of this repo, click **Use this template**, then **Create a new repository**. Name it `hero-screen`, set it to **Public**, and click **Create repository**.

Check: you are on `github.com/YOUR-NAME/hero-screen` and it has the same files as the starter.

## 3. Turn on GitHub Pages

In your new repo: **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **GitHub Actions**.

Check: the Pages screen says the source is GitHub Actions. If the Actions tab already shows a red X, that is the copy from step 2 running before Pages was on. Your first push in step 6 fixes it.

## 4. Clone it to your laptop

In the VS Code terminal, replace YOUR-NAME with your GitHub username:

```
git clone https://github.com/YOUR-NAME/hero-screen.git
cd hero-screen
code .
```

Check: VS Code opens a window showing the project files.

## 5. Install and run it

In the terminal of that new window:

```
npm install
npm run dev
```

Check: the terminal prints a Local address like `http://localhost:5173/`. Open it. You see "Your Hero Screen starts here." Press Ctrl+C in the terminal to stop it.

## 6. Make a change and put it on the web

Open `src/App.jsx` and change the heading text to your name. Save. Then:

```
git add .
git commit -m "First change"
git push
```

The first push may ask you to sign in to GitHub. Follow the prompt in the browser.

Check: on GitHub, the **Actions** tab shows a green check within about two minutes. Your live URL is `https://YOUR-NAME.github.io/hero-screen/`. Open it in an incognito window. You see your name.

## 7. Before you ask the AI for anything

Fill in `context.md` and the Design Intent section of `README.md`. The AI gets your context before it builds anything.
