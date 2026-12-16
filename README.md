# PostToCard

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-24-5FA04E?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Turn a public X (Twitter) post into a shareable image card. Paste a post URL, choose a light or dark style, and download the generated card.

## Live demo

- **Web app:** [post-to-card.netlify.app](https://post-to-card.netlify.app)
- **API:** [posttocard-backend.vercel.app](https://posttocard-backend.vercel.app)

## Features

- Fetch post text, author details, media, and engagement stats from an X post URL.
- Choose light or dark card themes.
- Download a high-resolution PNG image.
- Create a QR code linking to the original post.
- Render emoji and English/Persian text.

## Screenshots

### Main page
<img src="https://github.com/acornCore-2000/PostToCard/blob/main/frontend/public/screenshots/mainpage.png?raw=true" width="200" alt="Main page" />

### Light mode
<img src="https://github.com/acornCore-2000/PostToCard/blob/main/frontend/public/screenshots/light_mode.png?raw=true" width="200" alt="Light mode" />

### Dark mode
<img src="https://github.com/acornCore-2000/PostToCard/blob/main/frontend/public/screenshots/dark_mode.png?raw=true" width="200" alt="Dark mode" />

## Tech stack

**Frontend:** React 19, TypeScript, Vite, React Router, Axios, `html-to-image`, `qr-code-styling`, Twemoji, and Vazirmatn/Inter fonts  
**Backend:** Node.js, Express, TypeScript

## Run the frontend locally

### Prerequisites

- Node.js and npm

```bash
git clone https://github.com/acornCore-2000/PostToCard.git
cd PostToCard/frontend
npm ci
```

Create `frontend/.env` with the API URL, then start the dev server:

```env
VITE_API_URL=https://posttocard-backend.vercel.app
```

```bash
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`). To use a different API deployment, change `VITE_API_URL` and restart Vite. The API is deployed separately; the repository's backend entry point exports the Express app for its hosting platform and does not provide a standalone local listening script.

## Usage

1. Open the live app or your local frontend.
2. Paste a public X post URL and choose a theme.
3. Generate the card, then download it as a PNG.
4. Scan its QR code to open the original post.

## Supported platform

PostToCard currently supports X (Twitter) posts.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
