# Smriti's Annaprashan invitation

A static invitation website for 26 December 2026. Open `index.html` directly, or run `python -m http.server 4173` in this folder and visit `http://localhost:4173/`.

The hero uses Smriti's supplied photograph in `smriti-photo-rose.jpg`. WhatsApp and other link previews use `share-banner-whatsapp.jpg`, an optimized copy under 600 KB hosted on the same site. The original card artwork remains in `invitation-card.png`. The site requires no build step. Google Fonts needs an internet connection; local fallback fonts are provided.

Guests can circle the spoon around the kheer bowl to open the invitation, or use the visible skip button. Arrow keys and Enter work with the opening bowl, and the footer can replay it. The hero responds to scrolling and has gently falling leaves; the date has a scratch reveal; and opening the blessing card releases petals and leaves. Reduced-motion preferences are respected.

The opening plays the family's supplied `Tu Hain Toh` recording, trimmed to begin at 0:32 of the original file, at full volume. The trimmed audio loops from that point. Playback starts on page load when the browser permits autoplay; otherwise it starts when a guest first stirs or opens the invitation. No video or music toggle is shown.

The card did not specify a ceremony time, so the site does not show one. RSVP was removed at the user's request.
