# Score Player

Open a MusicXML or ABC score file, or upload a photo or PDF of sheet music for AI to read. The page redraws the score and plays it back, lighting up a piano keyboard as it goes.

## Features

- **Open score files exactly (no AI).** MusicXML (.musicxml, .xml, compressed .mxl) and ABC files open directly with every note exact. Export MusicXML from MuseScore, Finale, Sibelius, Dorico, Flat or Noteflight, or download it from MuseScore.com. The importer reads parts and piano staves, keys, meters, clefs, accidentals, chords, ties, tuplets, repeats and endings, dynamics, tempo and transposing instruments. Only the first voice on each staff is kept, and grace notes and lyrics are skipped. MIDI is not supported yet.
- **Read scores with AI.** Photos or PDFs, up to 40 pages, read 3 pages at a time and joined into one score.
- **Hear each part on its own instrument.** Piano, recorder, flute, violin, cello, clarinet, trumpet, organ or marimba, with an octave setting per part (soprano recorder sounds an octave higher than written).
- **Practice tools.** Play solo only, accompaniment only, or everything, with tempo from 40% to 160% and looping.
- **Make an accompaniment track.** Save the checked parts as an MP3, with an optional one-bar count-in.
- **Arrange or transpose.** Tell it what each part was written for (concert pitch, B♭, F, E♭ and more) and what it should be played on (recorders, strings, winds, brass, voices, piano). It picks a key that fits the new instruments, keeps the parts in order, writes the right clefs and transpositions, and marks any note that is still out of range in red. You can also choose the key yourself.
- **Fingering charts.** Turn on fingerings for any part: soprano, alto, tenor and bass recorder (Baroque or German), saxophone, flute, B♭ clarinet, trumpet or cornet, baritone (treble or bass clef), euphonium, BB♭ tuba (3 valves), horn in F, trombone slide positions, violin, viola, cello and double bass (first position), guitar, ukulele, Boomwhacker colors, Orff xylophone bars, handbells and piano keys. Diagrams appear under the notes, a live panel shows each note as it plays, and tapping a note shows its fingering. Sources: Dolmetsch (Baroque recorder), the Woodwind Fingering Guide (German recorder, saxophone, flute, clarinet), Ole Miss low brass charts as published on euphonium chart sites (3-valve pattern; tuba uses the same pattern an octave lower), the Standard of Excellence band method (trombone), and the Boomwhackers set colors. Some tuba method books finger a few notes differently, so follow your teacher where they differ.
- **Big view that follows along.** Pressing Play opens a full-screen score with bigger notes (A− and A+ change the size). The view scrolls by itself to keep the line being played in sight; turn Follow off to scroll yourself.
- **Start anywhere and repeat a section.** Tap any note to play from there (green mark). Press Set end and tap a later note (orange mark) to choose a section; with Loop on it repeats, with Loop off it stops at the end. Clear goes back to the whole piece.
- **Tidy layout.** Settings sit in five tabs (Open, Parts, Fingering, MP3, Arrange) beside the score. On a wide screen the tabs stay in view while you scroll the score, and the page remembers the last tab you used.
- **Fix mistakes.** Edit the ABC notation if the AI misreads a note.

## AI reader

On GitHub Pages (or any normal website), the page reads scores with **Google Gemini** using each visitor's own API key:

1. Get a free key at https://aistudio.google.com/apikey
2. Open "AI reader settings (Gemini)" on the page, paste the key and press Save.

The key is stored only in that browser (localStorage) and is sent only to Google. Never put your own key into the code, because anyone could read it there. The model defaults to `gemini-flash-latest` and can be changed in the same panel.

When the page is opened as an artifact inside claude.ai, it uses Claude instead and needs no key.

## Publish on GitHub Pages

1. Create a new public repository, for example `score-player`.
2. Upload everything in this folder (keep the instrument folders as they are).
3. Go to **Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/score-player/`.

## Files

- `index.html` is the whole app.
- `piano/`, `flute/`, `violin/`, `cello/`, `clarinet/`, `trumpet/` hold the instrument recordings.
- Libraries load from public CDNs: abcjs (score drawing and timing), pdf.js (PDF pages) and lamejs (MP3 encoding).

## Credits and licenses

- Piano: [Salamander Grand Piano V3](https://archive.org/details/SalamanderGrandPianoV3) by Alexander Holm, CC BY 3.0.
- Flute, violin, cello, clarinet, trumpet: [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments) by Nicholas Brosowsky, CC BY 3.0.
- Recorder, organ and marimba are synthesized in the browser.
- [abcjs](https://github.com/paulrosen/abcjs) (MIT), [pdf.js](https://github.com/mozilla/pdf.js) (Apache 2.0), [lamejs](https://github.com/zhuker/lamejs) (LGPL 3.0).

Made by Hyeonho Henry Yu, Ph.D. If this tool helps you, you can [buy me a coffee](https://buymeacoffee.com/henryyu).
