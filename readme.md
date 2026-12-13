# YouTube Plus

YouTube Plus is a Chrome extension backed by a Next.js API that keeps a synced list of watched videos.

## Features

- Mark videos as watched
- Hide watched videos
- Sync watched state across devices

## How to install the Chrome extension

1. Clone this repository to a permanent folder on your computer:
   ```bash
   git clone https://github.com/italodeandra/youtube-plus.git
   ```
2. Open Chrome (or any Chromium browser) and go to `chrome://extensions/`.
3. Enable **Developer mode** using the toggle in the top right.
4. Click **Load unpacked** and select the [`extension/`](extension) folder inside the cloned repository.
5. Open (or reload) any `https://www.youtube.com` tab.

The extension automatically connects to the hosted production API by default (`https://youtube-plus.italodeandra.de/api`).

### Updating the extension

1. Pull the latest changes in your local clone:
   ```bash
   git pull
   ```
2. Open `chrome://extensions/` and click the reload button on the **YouTube Plus** card.
3. Reload open YouTube tabs so the updated content script runs.

## Local development

1. Install dependencies with `npm install`.
2. Create `.env.local` from `.env.example`.
3. Start the API with `npm run dev`.
4. Load the [`extension/`](extension) directory as an unpacked extension in Chrome.

## Local API override

The extension defaults to the hosted API. To point a YouTube tab at a local backend, run this in the browser console:

```js
localStorage.setItem("ytplus-api-url", "http://localhost:3000/api");
```

To switch the tab back to the hosted API:

```js
localStorage.removeItem("ytplus-api-url");
```
