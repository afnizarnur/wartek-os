<div align="center">
  <img src=".github/icon.svg" width="64" alt="">
  <h1>Wartek OS</h1>
  <p>A Mac-style desktop in the browser, where teammates build their own widgets.</p>
  <p><a href="CONTRIBUTING.md">Contributing</a></p>
</div>

## Install

```bash
npm install
npm run dev
```

It opens at `http://localhost:5173`.

## Use

Open a widget from its icon on the desktop. There are 17 so far, including Sticky Notes, Team Mood, Pomodoro, Hex Converter, Kalender, Weton Hari Ini, Savings Jar and Kata-Kata Hari Ini.

## Add your widget

1. Copy the template:

```bash
cp -r src/apps/_templates src/apps/<your-widget>
```

2. Put its name, author and icon in `manifest.json`.
3. Build it in `index.html`, `style.css` and `main.js`.
4. Refresh the page, and the icon appears on the desktop.

Widgets are kept apart, so yours can't break the rest. Save data with `localStorage`. The full guide is in [CONTRIBUTING.md](CONTRIBUTING.md).

## Develop

```bash
npm test
npm run lint
npm run build
```

It's built with React and Vite, with no CSS framework.

## License

MIT © [Afnizar Nur Ghifari](https://afnizarnur.com)
