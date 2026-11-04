# Lialina Variations (Questions. Answers)

An interactive browser-based work connecting Olia Lialina’s net-art logic with the melodic contour of Charles Ives’ *The Unanswered Question*.

## How it works

When the work is started, it randomly selects five sites from a list of eleven search engines:

- Google
- Bing
- DuckDuckGo
- Yahoo
- Brave
- Startpage
- Ecosia
- Qwant
- Mojeek
- Yandex
- Baidu

The page contacts the selected sites sequentially by requesting their favicon URLs. The elapsed time for each request is measured in the browser. This latency determines the duration of a synthesized tone, while the pitch follows a fixed five-note sequence.

## Musical structure

The five pitches are:

| Note | Frequency |
|---|---:|
| B♭4 | 466.16 Hz |
| C♯4 | 277.18 Hz |
| E4 | 329.63 Hz |
| E♭5 | 622.25 Hz |
| C5 | 523.25 Hz |

Each note appears on the musical staff when it is played. The corresponding search engine's name is displayed above the note, and the measured latency appears below it. The active note and its labels are highlighted.

The page also randomly selects one of five color palettes when it loads.

## Running the work

1. Open the page in a modern browser.
2. Select **Start** to begin.
3. Five randomly selected sites are contacted sequentially.
4. A tone is generated for each site, and its corresponding note appears on the staff.
5. Select **Stop** to stop the sequence.

Audio is generated using the browser's Web Audio API. Playback begins only after the user presses Start, as required by browser audio permissions.

## Technical notes

- The work is contained in a single HTML file. Its HTML, CSS, JavaScript, SVG notation, and audio synthesis are all included.
- No server-side code, build process, package installation, or external JavaScript library is required.
- Requests to favicon URLs use `fetch()` with `mode: "no-cors"`. The browser does not expose the response contents or HTTP status codes; the work measures elapsed request time.
- Measured latency can vary depending on network conditions, browser behavior, caching, and the availability or response time of each site. It represents browser-measured request latency, not the search engine's internal processing time.
- The work can be hosted on GitHub Pages or another static web hosting service.

## Source

The complete implementation is contained in `index.html`.
