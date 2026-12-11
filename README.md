# PromptStudio

A Chrome extension that lets you save, organize and reuse your prompts directly inside **ChatGPT**, **Claude** and **Gemini**.

Built with **React**, **TypeScript** and **Zustand**, on top of an ASP.NET Core backend: [PromptStudio-API](https://github.com/yasinserhatpeker/PromptStudio-API).

## Features

- **Works where you chat:** a content script adds PromptStudio to chatgpt.com, claude.ai and gemini.google.com.
- **Save prompts in one click:** bookmark a prompt and file it under a category or collection.
- **Collections and categories:** organize prompts into your own collections and built-in categories.
- **Dashboard:** search, filter and manage everything you saved.
- **Account sync:** sign in with your PromptStudio account; prompts are stored by the API, not only in the browser.
- **Secure sessions:** JWT access and refresh tokens kept in `chrome.storage`, with the auth state managed in a Zustand store.

## Tech Stack

| Area | Technologies |
|---|---|
| UI | React, TypeScript, Tailwind CSS, lucide-react |
| State | Zustand |
| HTTP | Axios, jwt-decode |
| Build | Vite |
| Platform | Chrome Extension, Manifest V3 |

## Project Structure

```
src/
├── content/      # Content script injected into ChatGPT, Claude and Gemini
├── components/   # Login, Dashboard, BookmarkModal, CreateCollectionModal
├── services/     # API clients for auth, users, prompts and collections
├── store/        # Zustand auth store
├── constants/    # Category definitions
└── types/        # Shared API types
public/
└── manifest.json # Chrome extension manifest (MV3)
```

## Getting Started

**Requirements:** Node.js, Google Chrome, and a running [PromptStudio-API](https://github.com/yasinserhatpeker/PromptStudio-API) (default: `http://localhost:5119`)

1. Install the dependencies and build the extension:

   ```bash
   npm install
   npm run build
   ```

2. Open `chrome://extensions`, turn on **Developer mode** and click **Load unpacked**.
3. Select the `dist` folder.
4. Open ChatGPT, Claude or Gemini and sign in to PromptStudio.
