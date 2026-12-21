# Brief: one-page portfolio (galonce.github.io)

## Context
I'm Gal, a motion designer (10+ years, Bezalel, 4.5 years in-house at Kaltura) moving into real-time simulation, technical art and interfaces for complex systems. This page is the link I send with outreach. A recruiter should understand who I am and see my best work in 30 seconds. It should look designed, not templated, but stay small: one sitting to build.

## Setup
- Repo: `galonce.github.io` (user site, served at the root). Beadboard stays where it is at `/Beadboard`.
- One `index.html` with inline or one linked CSS/JS file. Plain HTML, CSS and vanilla JS. No framework, no build step, no dependencies.
- Assets in `/assets` (videos, posters, OG image).
- US English throughout.

## Look and feel
- Dark, minimal, confident. Near-black background, off-white text, one accent color (a warm glow that echoes the Flow Lab liquid). Define colors as CSS variables.
- Big, tight display type for the name; a clean sans for body. One Google Font pair at most.
- Generous spacing, strong hierarchy, nothing decorative that isn't doing a job.
- No photo of me.

## Structure (top to bottom, nothing else)
1. **Header**
   - Name: `[Full name]`
   - One line: "Motion designer building real-time simulations and interfaces for complex systems."
   - **The one live touch:** a subtle particle field behind the header on a `<canvas>`. Particles drift slowly and part/swirl around the cursor (touch on mobile). Quiet, not a screensaver. Must:
     - respect `prefers-reduced-motion` (render a static frame instead)
     - pause when the header is offscreen or the tab is hidden
     - cap particle count by screen size; stay smooth on a mid-range laptop and phone
2. **Work** — three cards. Flow Lab is the lead: larger, full width. The other two sit below it side by side (stacked on mobile). Each card: looping muted autoplay video (`playsinline`, poster image, lazy-loaded, only plays when visible), a title, two lines of text, one link.
   - **Flow Lab** — "GPU fluid simulation for Meta Quest 3: tracked hands reach into a liquid that responds in real time. SPH written from first principles in compute shaders, holding 72fps on device, designed around comfort and clear interaction." Link: case study `[URL TBD]`.
   - **Motion design at Kaltura** — "Four and a half years of broadcast and UI motion: product launches, sales-kickoff assets, and animating the product's interface designs so they read clearly on screen." Link: showreel `[URL]`.
   - **Beadboard** — "An offline app I built for designing fuse-bead art with my kids: photo-to-pattern conversion, perceptual color matching, printable pegboard layouts." Link: https://galonce.github.io/Beadboard
3. **Currently building** — one small line: "Currently building: a wildfire operator interface where the operator sees only what drones report, with a probabilistic forecast and decision support."
4. **Contact** — email `[email]` and LinkedIn `[URL]`. Small, at the bottom.

## Technical requirements
- Fully responsive; no horizontal scroll at phone width.
- Videos: H.264 MP4, ~1280px wide, short loops, ideally under 5MB each. Use placeholder posters/videos until the real files exist, with clear `TODO` comments.
- Link previews matter (the link gets pasted into LinkedIn and WhatsApp): set `<title>`, meta description, and Open Graph/Twitter tags with an OG image at `/assets/og.png`.
- Accessible: semantic HTML, alt text/aria labels, visible focus states, good contrast.
- Fast: no heavy libraries, lazy-load everything below the header.

## Don't
- Don't add sections, nav menus, skill bars, testimonials or an "About me" block.
- Don't invent claims or numbers beyond the copy above.
- Don't over-animate. The header particles are the only motion besides the videos.
