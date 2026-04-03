# 🧘 Focus Mode Chrome Extension

A simple Chrome Extension that helps you stay focused by removing distractions from Chrome’s official documentation pages.

---

## 🚀 Features

* 🔘 Toggle **Focus Mode ON/OFF** by clicking the extension icon
* 🧹 Hides unnecessary UI elements (navigation bars, side panels, etc.)
* 📖 Displays only the main article content for distraction-free reading
* ⚡ Works on:

  * Chrome Extensions Documentation
  * Chrome Web Store Documentation

---

## 🛠️ How It Works

* When the extension is installed, the badge shows **"OFF"**
* Clicking the extension:

  * Toggles between **ON** and **OFF**
  * Injects or removes a CSS file (`focus-mode.css`)
* The CSS:

  * Hides everything on the page
  * Restores only the `<article>` content

---

## 📁 Project Structure

```
focus-mode-extension/
│
├── manifest.json
├── background.js
├── focus-mode.css
├── images/
│   ├── icon-16.png
│   ├── icon-32.png
│   ├── icon-48.png
│   └── icon-128.png
```

---

## ⚙️ Installation

1. Download or clone this repository
2. Open Chrome and go to:

```
chrome://extensions/
```

3. Enable **Developer Mode** (top right)
4. Click **Load unpacked**
5. Select the project folder

---

## 🧪 Usage

1. Open:

   * https://developer.chrome.com/docs/extensions
   * OR https://developer.chrome.com/docs/webstore

2. Click the extension icon

3. Toggle Focus Mode:

   * **ON** → Distraction-free view
   * **OFF** → Normal page

---

## 🔐 Permissions Used

* `activeTab` → Access current tab
* `scripting` → Inject/remove CSS dynamically

---

## 🎯 Future Improvements

* Add support for more websites
* Add custom theme options (dark/light focus mode)
* Add keyboard shortcut toggle
* Add popup UI for better control

---

## 🧑‍💻 Author

Built as a productivity-focused Chrome Extension project.

---

## ⭐ Contributing

Feel free to fork, improve, and submit a PR!

---

## 📜 License

This project is open-source and available under the MIT License.
