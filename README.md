
<p align="center">
  <img src="assets/delusify-splash screen.png"
       alt="Delusify — A tune to your delulu"
       width="100%">
</p>

<h1 align="center">🎧 Delusify</h1>

<p align="center">
  <strong>A tune to your delulu.</strong>
  <br>
  For the overthinkers, daydreamers and professional delusionals.
</p>

<p align="center">
  A retro-inspired, responsive music-player web app built with
  <strong>HTML, CSS and vanilla JavaScript.</strong>
</p>

---

## 🏠 Homepage Preview

<p align="center">
  <img src="assets/delusify home.png" alt="Delusify Homepage" width="100%">
</p>

## ✨ Features

- Welcome screen and responsive navigation
- Home and mood discovery
- Search interface
- Jamendo API integration hook
- Local demo catalogue and synthesized audio fallback
- Player controls, favourites and recently played
- Playlist creation and collections
- Community demo feed with local likes and posts
- Guest profile, theme toggle and simple music-personality picker
- LocalStorage persistence

## 🚀 Getting Started

### Run Locally

1. Extract the ZIP.
2. Open the `delusify` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code **Live Server** extension.
4. Click **Enter Delusify**.

No Node.js, React, Vite or build process is required.

## 🛠️ Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Jamendo API
- Browser LocalStorage

## 🎵 Connect Jamendo API

1. Create an application at https://developer.jamendo.com/
2. Copy its Client ID.
3. Open `config.js`.
4. Set `jamendoClientId` to your Client ID:

```js
window.DELUSIFY_CONFIG = {
  jamendoClientId: "YOUR_CLIENT_ID",
  useJamendo: true
};
```

Jamendo's read API requires a Client ID. The app requests tracks from the Jamendo v3 API and uses returned stream URLs.

Review Jamendo's current API terms, track licences, attribution requirements and permitted use before publishing or submitting the project.

A Client ID is not a private secret, but do not place OAuth access tokens or other private credentials in frontend code.

### Official Documentation

- https://developer.jamendo.com/v3.0/tracks
- https://developer.jamendo.com/v3.0/authentication
- https://developer.jamendo.com/v3.0/docs

## ⚠️ Prototype Limitations

- The fallback audio is a tiny browser-generated tone, not a commercial song or a full demo music catalogue.
- Live streaming and real search require a valid Jamendo Client ID and a working network connection.
- The community feed, likes and profile are local demo interactions stored in this browser only.
- There are no real accounts, cross-device sync, WebSockets, direct messages, push notifications, or server-side privacy controls yet.
- The expanded-player, queue, and advanced playlist-management experiences are initial foundations and can be extended in the next development pass.

## 🔮 Future Improvements

1. Add a polished track detail/queue panel and full expanded player.
2. Improve playlist track management (add/remove/reorder).
3. Build the full personality quiz and recap dashboard.
4. Add a backend for accounts, profiles, playlists and social activity.
5. Implement WebSockets and real-time notifications for the community.

## 📁 Project Structure

```text
delusify/
├── assets/
│   ├── delusify-splash-screen.png
│   └── delusify-home.png
├── index.html
├── styles.css
├── app.js
├── config.js
└── README.md
```

---

<p align="center">
  Made with ❤️ and a little delusion.
  <br>
  <strong>Delusify — A tune to your delulu.</strong>
</p>
