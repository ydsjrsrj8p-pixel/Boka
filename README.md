# Boka Audio Stickers

A static, mobile-first Arabic web app for previewing a video, sharing the original video, and attempting browser-side audio extraction where supported.

## Deploy from iPhone
1. Sign in to GitHub in Safari.
2. Open https://github.com/new and create a public or private repository named `boka-audio-stickers`.
3. Choose **Add file → Upload files** and upload `index.html`, `package.json`, and `vercel.json` from this project folder (extract the ZIP in the Files app first).
4. Commit the files.
5. In Vercel, choose **Add New → Project**, import `boka-audio-stickers` from GitHub, and deploy with the default settings. No build command is required; output directory is `.`.
6. Open the generated Vercel URL in Safari.

## Limitations
This is not a WhatsApp-linked bot and does not generate a native WhatsApp audio sticker. It does not request a phone number, pairing code, or WhatsApp session. Audio extraction relies on browser MediaRecorder support and may not work for every iPhone/Safari version or video codec.
