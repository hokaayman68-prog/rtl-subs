# rtl-subs

Check and repair Arabic, Persian, Urdu and Hebrew subtitles (SRT and WebVTT).

أداة لفحص وإصلاح ملفات الترجمة العربية والفارسية والأردية والعبرية.

It finds text saved in the wrong encoding, Latin punctuation in Arabic text, lines
that may display out of order, long lines, fast reading speeds and bad timings,
then repairs what it safely can. It has no dependencies.

## Command

Needs Node.js 20 or newer. Not on npm yet, so run it from a copy of this repository:

```sh
node bin/rtl-subs.js check movie.srt
node bin/rtl-subs.js fix movie.srt -o movie.fixed.srt
node bin/rtl-subs.js --help
```

## Web page

Serve this folder with any web server, or turn on GitHub Pages for the repository
root, and open `index.html`. Files stay on your device.

## Limits

- Files that are not Unicode are assumed to be windows-1256. For old Hebrew files,
  pass `--encoding windows-1255`.
- Text stored backwards is not detected, and ASS/SSA files are not supported.

## Tests

Run `npm test`, or open `test/index.html` from a web server.

MIT licensed.
