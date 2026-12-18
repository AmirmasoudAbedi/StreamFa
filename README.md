# StreamFa 

<p align="center">
  <img src="https://img.shields.io/badge/StreamFa-Persian%20Live%20Tracker-e8734a?style=for-the-badge" alt="StreamFa" />
  <img src="https://img.shields.io/badge/Kick-Supported-53FC18?style=for-the-badge" alt="Kick" />
  <img src="https://img.shields.io/badge/Twitch-Supported-9146FF?style=for-the-badge" alt="Twitch" />
</p>

<p align="center">
  A live-stream discovery dashboard dedicated to Persian streamers on Kick and Twitch.
</p>

<p align="center">
  <a href="https://amirmasoudabedi.github.io/StreamFa/"><strong>🌐 Visit StreamFa</strong></a>
  ·
  <a href="https://github.com/AmirmasoudAbedi/StreamFa">GitHub Repository</a>
</p>

---

## Preview

<p align="center">
  <a href="https://amirmasoudabedi.github.io/StreamFa/">
    <img src="https://image.thum.io/get/width/1200/crop/850/https://amirmasoudabedi.github.io/StreamFa/" alt="StreamFa dashboard preview" width="100%" />
  </a>
</p>

## About

**StreamFa** is a lightweight live-stream tracker built specifically for the Persian streaming community.

It brings Persian-speaking live streamers from **Kick and Twitch** together in a single, convenient dashboard.

Whether you're looking for your favorite Persian streamer, discovering new creators, or checking what's currently popular in the community, StreamFa makes it easier to find live content without switching between platforms.

The goal is simple: make discovering Persian live streams easier.

## Features

-  **Persian streamer discovery** — Focused on the Persian-speaking streaming community.
- **Kick & Twitch integration** — Discover live streamers across both platforms.
- **Live statistics** — See the number of active streams, total viewers, and most-watched category.
- **Smart search** — Search streamers, stream titles, and categories.
- **Platform filters** — Browse all streams or filter by Kick and Twitch.
- **Category browsing** — Explore streaming categories and their stream counts.
- **Multiple sorting options**:
  - Most viewers
  - Least viewers
  - Recently started
  - Alphabetical order
- **Automatic refresh** — Stream information updates every 60 seconds.
- **Stream previews** — Thumbnails, streamer avatars, titles, categories, and viewer counts.
- **Responsive interface** — Optimized for desktop, tablet, and mobile.
- **Lightweight experience** — Built with plain HTML, CSS, and JavaScript.

## Platforms

| Platform | Support |
|---|---|
| Kick | Live stream tracking |
| Twitch | Live stream tracking |

Stream cards link directly to the corresponding live broadcasts on their original platforms.

## Data & API

StreamFa uses the live-stream API provided by **Rwinshow (StreamFa)**.

**API endpoint:**

```text
https://streamfa.com/api/streams/live
```

The application accesses this endpoint through a CORS proxy:

```text
https://proxy.cors.dev/https://streamfa.com/api/streams/live
```

The API provides the live-stream information used by the dashboard, including streamer details, platform information, categories, thumbnails, and viewer statistics.

**API credit:** Rwinshow — [streamfa.com](https://streamfa.com/)

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Fetch API
- GitHub Pages

No frontend frameworks, package managers, or build tools are required.

## Getting Started

Run StreamFa locally in just a few steps.

### Clone the repository

```bash
git clone https://github.com/AmirmasoudAbedi/StreamFa.git
```

### Open the project

```bash
cd StreamFa
```

Open `index.html` in your browser or serve it using a local development server.

No dependencies or build steps are needed.

## Project Structure

```text
StreamFa/
├── .github/
│   └── workflows/
└── index.html
```

The application is currently self-contained in a single HTML file, including its styles and JavaScript.

## Deployment

StreamFa is deployed using GitHub Pages.

To deploy your own copy:

1. Fork the repository.
2. Open **Settings → Pages**.
3. Select the `main` branch.
4. Save your configuration.

GitHub Pages will publish the website.

## Credits

- **API provider:** [Rwinshow / StreamFa](https://streamfa.com/)
- **Project & interface:** [Amirmasoud Abedi](https://github.com/AmirmasoudAbedi)
- **Streaming platforms:** [Kick](https://kick.com/) · [Twitch](https://www.twitch.tv/)

## Contributing

Suggestions, bug reports, and contributions are welcome!

Feel free to open an issue or submit a pull request.

---

<p align="center">
  <strong>StreamFa </strong>
  <br />
  Persian streams. One place. Two platforms.
</p>

<p align="center">
  Made with ❤️ for the Persian streaming community.
</p>
