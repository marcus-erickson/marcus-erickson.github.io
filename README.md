# AI Builds

A one-page index of my public desktop apps, Claude skills and Chrome extensions. Each card links to the repository and any available project page or download.

## Jira Quick Capture

[Project page](https://marcus-erickson.github.io/JiraCapture/) · [Windows preview](https://github.com/marcus-erickson/JiraCapture/releases/tag/v0.2.0) · [Windows build](https://github.com/marcus-erickson/JiraCapture#build-on-windows) · [Experimental Mac build and installation](https://github.com/marcus-erickson/JiraCapture#build-and-install-on-mac)

The download is a Windows ZIP. Keep the card’s download URL and version description in sync with published releases. Video capture with optional narration is in development.

## Add a project

1. Open `projects.json` and add an entry to a group, or add a new group.
2. Run `python3 build.py` to rebuild `index.html`.
3. Commit and push. GitHub Pages serves `index.html`.

Each entry has `name`, `repo` (the repository name under marcus-erickson), `description` and `tags`. `page` and `download` are optional, and a card shows a button only for the ones it has.

## Disclaimer

These repositories are provided "AS IS", with no guarantees or warranties of any kind, express or implied.

Feel free to clone, use, modify, and experiment with the code. However, use it entirely at your own risk. I make no guarantees regarding functionality, reliability, security, accuracy, or fitness for any particular purpose.

I am not responsible for any damages, data loss, security issues, or other consequences resulting from the use, modification, or distribution of this code.

Use it, learn from it, build on it — just don't assume it's production-ready or supported.
