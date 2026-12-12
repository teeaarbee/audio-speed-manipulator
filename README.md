# Audio Speed Manipulator

A single page web app for speeding up or slowing down an audio file in the browser. Load any audio file, pick a speed between 0.5x and 2x (in 0.1 steps), preview it, see the new duration, and download the result as a WAV file. Nothing is uploaded; the processing happens with the Web Audio API on your machine.

The export resamples the audio with linear interpolation, so the pitch moves with the speed (faster sounds higher, like a tape). The in-browser preview uses the audio element's playback rate, which most browsers play with pitch correction, so the preview and the exported file can sound slightly different.

## Running locally

```bash
npm install
npm run dev       # http://localhost:3000
npm run build     # static export in out/
```

Built with Next.js 13 (static export), TypeScript, Tailwind CSS and shadcn/ui. The whole app is in `app/page.tsx`.

Status: small utility from January 2025, not maintained.
