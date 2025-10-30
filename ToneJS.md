## Prerequisites:

Run the following:

`npm install tone`

## To get to the ToneJS test page:

Run the project locally using ‘npm run dev’

Click the blue button labeled ‘Go to ToneJS testing page’

To make edits to the page, go to page.tsx located in ‘frontend>app>tonejs>page.tsx’

## Current features in the test page:
Playing a single note

Playing an arpeggio

## Capabilities with ToneJS:
* Play individual notes
* Play melodies
* Play chords
* Test rhythm
* Audio input
* Limited audio analysis
* Can record audio input but can’t for example identify the note being input

## Common usage in JavaScript: (Example - playing a note)

`await Tone.start();`

`const synth = new Tone.Synth().toDestination();`

`synth.triggerAttackRelease(note, duration);`

### Explanation of code:

"await Tone.start()" is generally called after a user hits a button to play sound and must be called before any other sound functions are called

The variable synth is created with the tone being the synthesizer (indicated by .Synth()) and routes to the user's audio system with .toDestination()

'triggerAttack' means play ‘note’ and 'Release' means to release after ‘duration’