# Changelog

## Unreleased

- Sign-on's token exchange uses rustls' aws-lc-rs provider instead of *ring*,
  which rustls has deprecated for lacking post-quantum algorithms. The exchange
  now prefers a hybrid post-quantum key exchange where the identity provider
  supports one.
- The HMAC and SHA-2 crates move to a new major series. The session cookie is
  computed the same way, so the upgrade signs nobody out.

## 0.4.1

- Turning pages quickly no longer breaks the reader. Progress and the address
  were written on every turn, and Safari throws once a page replaces its
  history entry about a hundred times in a few seconds; both are now written
  when turning stops, and when the reader closes.
- The reader keeps the display's frame rate while pages are dragged and
  zoomed. Its bars are opaque instead of blurring the page beneath every frame,
  the shop underneath no longer re-renders on each turn, and the document
  behind the reader is locked so it cannot scroll and resize the viewer.
- The shop scrolls more smoothly: the issue stickers no longer blend with the
  cover beneath, and the sign's flicker no longer repaints its glow.

## 0.4.0

- The server is rewritten in Rust (axum) and the image is built `FROM scratch`
  around a static musl binary, replacing bun's distroless image. Behaviour is
  unchanged, and the session cookie is computed the same way, so the upgrade
  signs nobody out.
- CI and CD are one workflow gated by `Checks`, with jobs skipped for domains
  a change does not touch. A release now needs a push that changes the version;
  a push that lands while the version is unpublished no longer releases it, and
  a manual run retries a failed release. The version tag is moved onto the
  image CI built rather than rebuilt.

## 0.3.4

- On wide screens a whole arc fits on its shelf, and the arrows are hidden;
  six covers overflowed by a few pixels, so the arrows scrolled by that much and
  appeared to do nothing.
- Corrects the description of #55 page 16, which swapped Channon and Yelena.
  Requires `transmet-pages:4`.

## 0.3.3

- Each character is named the same way throughout the transcripts ("Spider",
  not sometimes "Spider Jerusalem"), so a screen reader presents one person.
  Requires `transmet-pages:3`.

## 0.3.2

- Sign-on failed with a Bad Gateway when the pod shared a node with the
  ingress, because the token exchange went out to the provider's public
  hostname and Cilium drops that. The chart takes `oidc.backchannel` to reach
  the provider inside the cluster, and a failed exchange now returns to the
  login page instead of timing out.

## 0.3.1

- Shelves have arrow buttons for a mouse, which cannot scroll them sideways.
- While the reader's bars show, the page fits between them instead of under
  them.

## 0.3.0

- A text edition of each issue at `/text/<issue>`: a description of every page
  and its lettering, for screen readers. The reader uses the same text as alt
  text and announces it on each page turn. Dialogue is attributed to its
  speakers. Requires `transmet-pages:2`.

## 0.2.0

- Single sign-on through the jaritanet OIDC provider, with the password kept as
  a fallback. The chart takes `oidc` and returns the client to register.

## 0.1.0

- Reader, password gate, offline saving and the jaritanet chart.
