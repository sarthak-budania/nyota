# Nyota: animated invite maker

Type your event details, pick a theme, and download an animated video invite. *Nyota* (न्योता) is Hindi for "invitation".

## Features

- Four animated themes: Marigold, Stage, Kites and Lanterns
- A "Your own" theme: choose the colours and floating shapes, and add a background photo
- Invite wording and dates in English or Hindi
- Tall, square and wide formats
- Export as a 12-second video or a still image
- Shareable link that reopens the invite with its details filled in (an uploaded photo is not included)
- No sign-up and no server: what you type stays in your browser, unless you share a link, which contains it

## Run it

Open `index.html` in a browser. There is nothing to install.

Video export uses the browser's own recorder. It saves MP4 where the browser supports it and WebM otherwise.

## How it works

Everything is in one HTML file, with no libraries. Each frame is drawn on a canvas purely from the current time, so the preview, the seek bar and the exported video all use the same drawing code. Text animates word by word rather than letter by letter, because splitting Hindi words into letters breaks their joined characters.

Fonts are Rozha One and Mukta from Google Fonts. Offline, it falls back to system fonts.

## Built with Claude

A quick build made in one evening with Claude, which wrote the code.
