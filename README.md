# Big, Brave, Beautiful

A small one-page letter for a friend. The letter types itself out like a typewriter, with key-click sounds, and a song plays alongside it.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page. The letter, the styling and the song are all inside this one file. |
| `BigBraveBeautiful.mp3` | A copy of the song. The page already has the song built in, so this file is optional. |
| `README.md` | These notes. |

## Change the letter

1. Open `index.html` in a plain text editor (Notepad, TextEdit in plain-text mode, or VS Code).
2. Search for `paragraphs`.
3. Edit the words inside the quote marks. Each line in quotes is one paragraph.
   - Keep the quotes and the comma at the end of each line (except the last line).
   - Use `\n` for a line break inside a paragraph.
4. Save the file.

## Other settings

These are all in the `CONFIG` block near the top of the script in `index.html`:

- `pageTitle`: the text on the browser tab.
- `song.title` and `song.artist`: what the music player shows.
- `typingSpeedMs`: how fast the letter types (lower is faster).
- `typewriterSound` and `soundVolume`: the key-click sounds.
- `startScreen`: shows the "open the letter" button first.
- `playSongOnOpen`: starts the song when that button is tapped.
- `skipTypingForReducedMotion`: leave as `false` so the letter always types out. Set to `true` to show the whole letter at once for people who use "Reduce Motion".

## Publish with GitHub Pages

1. Upload `index.html` to a GitHub repository (Add file, then Upload files, then Commit changes).
2. Go to Settings, then Pages.
3. Under Branch, choose `main` and `/ (root)`, then Save.
4. After a minute or two, your page appears at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

Because the file is called `index.html`, the link needs no file name on the end.

## Works on

Phones, tablets and computers: iPhone and iPad (Safari, Chrome), Android (Chrome, Samsung Internet, Firefox), and Windows, Mac and Linux (Chrome, Edge, Firefox, Safari). Use a browser from the last few years.

## Notes

- If the letter fails to start for any reason, the page shows a short message instead of a blank screen. If you edit the letter and the page stops working, the usual cause is a missing quote mark or comma in the `paragraphs` list.
- On iPhones and iPads the sound is set to play even if the side silent switch is on.

- Browsers only allow sound after a tap, which is why the page starts with an "open the letter" button.
- On a public repository, anyone can read the letter and download the song.
- The page asks search engines not to list it.
