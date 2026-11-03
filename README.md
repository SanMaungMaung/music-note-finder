# Music Note Finder

Upload a song or a video and get its melody written out as do re mi, with violin fingering, so you can play it by reading the syllables.

- Fixed Do, Movable Do or numbered notation (1 2 3)
- Violin fingering for 1st position, colored by string (G, D, A, E)
- Rewrite the notes in another key, and fit them to the violin's range
- Play the song back at 0.5×, 0.75× or 1× with the current note highlighted
- Copy the notes as text

Everything runs in the browser. The audio file is analyzed on your device and is never uploaded.

## Files

- `index.html` is the whole app.
- `basic-pitch.js` holds the note-detection model and its decoding code.

## Credits

Note detection uses [Basic Pitch](https://github.com/spotify/basic-pitch-ts) by Spotify (Apache License 2.0), running on [TensorFlow.js](https://www.tensorflow.org/js) (Apache License 2.0).
