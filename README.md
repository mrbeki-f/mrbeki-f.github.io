# Portfolio

A one-page video editor portfolio. It's a single file, `index.html`, with no build step: open it in a browser.

## Add your videos (YouTube)

In `index.html`, search for **YOUR VIDEOS** and add one line per video:

```js
const FEATURED = [   // your main videos, shown big at the top
  { url: "https://youtu.be/VIDEO_ID", title: "Video title", client: "Channel", format: "Long-form" },
];
const VIDEOS = [
  { url: "https://www.youtube.com/watch?v=VIDEO_ID", title: "Video title", client: "Client", format: "Long-form", length: "12:40" },
  { url: "https://youtube.com/shorts/VIDEO_ID", title: "Video title", client: "Client", format: "Short-form" },
];
```

- Any YouTube link works: `watch?v=`, `youtu.be/`, or `/shorts/`. Shorts open in a tall player.
- Or use a video file instead of a link: put it in `videos/` and write `file: "videos/name.mp4", poster: "videos/name.jpg"`. Add `link:` to point the player's button somewhere (e.g. the X post).
- Hovering a card plays it silently; clicking opens it with sound. On phones, clips play silently while they're on screen.
- Thumbnails come from YouTube automatically.
- Each different `format` gets its own filter button.
- `FEATURED` videos show big at the top of the showcase; `VIDEOS` fill the grid below.

## Add your photo

Drop your portrait into this folder as **`photo.jpg`**. It replaces the illustrated placeholder automatically and is shown in black and white. A portrait shape (4:5) works best.

## Edit the rest

Search `index.html` for `EDIT:` comments to find your name, role, intro, about, skills, email and links.
