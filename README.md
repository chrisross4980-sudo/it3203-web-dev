# HTTP Field Notes - IT 3203

HTTP Field Notes is a static research site about HTTP semantics and the evolution from early web exchanges through HTTP/2 and HTTP/3. The project continues the previous milestone and adds responsive layouts for desktop, tablet, and narrow screens.

## Run locally

Open `index.html` in a current browser. The site uses local HTML, CSS, JavaScript, and SVG files; it does not need a build step or server.

## Pages

- `index.html` - overview, key terms, diagrams, and navigation to research pages
- `foundations.html` - request and response structure and HTTP semantics
- `history.html` - protocol timeline and comparison table
- `http2.html` - binary frames, streams, multiplexing, and HPACK
- `http3.html` - QUIC streams, transport, and QPACK
- `concepts.html` - methods, statuses, caching, state, and security
- `references.html` - standards and learning resources
- `about.html` - project purpose and responsive design notes
- `quiz.html` - ten-question timed self-assessment

## Shared assets

- `styles.css` - shared mobile-first stylesheet with tablet and desktop breakpoints
- `quiz.js` - countdown timer, answer checking, score summary, and retake behavior
- `assets/http-stack.svg` and `assets/http3-stack.svg` - local explanatory diagrams

The responsive breakpoints are 42rem and 64rem. The history comparison table scrolls inside a labeled, keyboard-focusable region. Quiz answer controls are at least 44 CSS pixels tall.

## Validation and publication

The accompanying Milestone 3 report summarizes the implementation and distinguishes completed code checks from viewport or phone evidence that still needs capture. This site is published from the `main` branch on GitHub Pages at https://chrisross4980-sudo.github.io/it3203-web-dev/. The homepage loaded successfully in Safari; exact viewport screenshots and physical smartphone evidence still need capture. Update the class tracking URL if the address changes.
