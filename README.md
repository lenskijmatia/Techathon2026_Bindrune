# Bindrune

**Winner of Best Technical Execution at Techathon Jelling 2026**, team **6ixpack**

Bindrune is an interactive museum game. Visitors place coloured rune stones on a physical map board, and a webcam watches the board. When a rune reaches its place, a question appears; turning the rune like a knob picks the answer. A 3D globe on a big screen follows along as the serpent Jörmungandr travels from **Jelling** to **Yorba Linda** to **Tokyo**.

<img width="1365" height="2048" alt="image" src="https://github.com/user-attachments/assets/9378b1f1-a2b3-488a-8ab4-dd6f4ac0b7fb" />


## How the game works

1. The board has 3 places, left to right: Jelling (Denmark), Yorba Linda (California) and Tokyo (Japan).
2. A riddle tells the visitor which place is next and which rune belongs there (Red, Blue or Yellow).
3. The webcam finds the circles and recognises each rune by its colour.
4. On the right place, a question with 4 answers appears. The visitor turns the rune to choose (dot up = A, right = B, down = C, left = D) and presses Space to lock it in.
5. A right answer opens the next place. After all 3, the journey is complete.

## My part: the sound guide for blind visitors (`rune-audio/`)

I built a spoken guide that lets a blind visitor play the whole game by ear. It is an add-on: it runs on top of the normal game without changing it, and only listens to the camera page and the board events.

**Guiding the hand with sound**
- Continuous beeps while the camera sees the right rune: **faster and higher as it gets closer** to its place, and played from the **left or right speaker** depending on the direction.
- Spoken directions when the direction or distance changes, e.g. *"Move it up and to the right, close."*
- A ding and *"That's Jelling. Let go of the rune."* when it arrives.

**Reading the game aloud**
- Riddles, questions and all 4 answers with their knob positions are read out.
- While the visitor turns the rune, a tick plays at every step and the selected answer is said, e.g. *"B: Knut"*.
- Right and wrong answers each get their own sound and spoken feedback.
- Helpful warnings: wrong rune, a place that isn't open yet, or *"Hold it by its sides with the coloured top facing up."*

**Computer vision on top of the camera page (about 16 times a second)**
- **Motion detection:** compares each frame with the previous one to see where a hand or rune is moving.
- **Background learning:** rune-coloured areas that never move (the brown map, shadows) are learned as background and ignored, and this keeps updating as the light changes.
- **Hand vs. rune:** skin can look like the red rune, so the guide runs its own stricter colour check and waits before deciding a rune was taken off, because a hand on top hides it.

**Calibrating with the game**
- Worked on the link between the camera page and the globe, so the sound guide and the game stay in sync.

**Made for real visitors**
- One message at a time; out-of-date messages are dropped, and the guide answers the visitor's action first.
- Keys to repeat (H), skip (N), and change the speaking speed (+ / −).
- Every spoken line is also shown as a large caption.

## Tech stack

- **JavaScript, HTML, Canvas**: runs entirely in the browser
- **Webcam input** with `getUserMedia`, colour detection and frame differencing for motion
- **Web Speech API** (`speechSynthesis`) for the voice
- **Web Audio API** (oscillators and stereo panning) for the direction beeps and sound effects
- **BroadcastChannel** to listen to the game's board events
- **Globe.gl / three.js** for the 3D globe (team)
- **C on an nRF54L15 board** for an NFC rune reader prototype (team)

## Run the sound guide

1. Double-click `rune-audio/start.bat` (Windows) or `rune-audio/start.command` (Mac). It serves the project on `http://localhost:8000` and opens the sound guide.
2. Set up the camera as described in `rune-vision/README.md`, then press **G** for the globe.
3. Press **V** (or the **Sound guide** button) to turn the guide on.

Needs Python 3 for the small local server, and Chrome or Edge.

## Team

Built by team 6ixpack (6 people) at Techathon Jelling 2026. Built quickly with AI-assisted coding.

## What I learned

- Designing for accessibility: turning a visual, physical puzzle into something you can play with sound alone
- Working with a live camera feed and dealing with real-world noise (light, shadows, hands covering objects)
- Building fast with a team under a hard time limit
