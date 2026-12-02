# flickr-shuffle

<img width="92" height="92" alt="holy shit" src="https://github.com/user-attachments/assets/9b3ed7a9-dce4-49ed-b198-7bcc9c1dfcad" />

[https://ockfeld.github.io/flickr-shuffle/](https://ockfeld.github.io/flickr-shuffle/)

## Overview

Custom static HTML photostream shuffle tool (`ockfeld archive // deep shuffle`) built by **Också Stewart** (`ockfeld`) for exploring the `ockfeld` Flickr archive (`user_id=185082625@N02`, 5,000+ photos).

After a `2112ms` splash screen, the tool redirects to a randomized Flickr search URL across multiple sort modes (`interestingness-desc`, `relevance`, `date-posted-asc`, `date-posted-desc`), page numbers (`1`–`250`), and a random seed (`_s`), jumping into a random segment of the photostream while keeping local sequential context intact above and below the landing point.

## Repository Structure

```text
flickr-shuffle/
├── index.html
├── favicon.ico
├── MS-Gothic.woff2
└── README.md
```

## How It Works

* **Splash Screen:** Renders a dark terminal-style card (`[ THE OCKFELD SHUFFLE ]`) styled in `MS Gothic` (`MS-Gothic.woff2` with `font-display: block` and preload support).
* **Randomized Stream Jump:** Picks a random sort mode and page (`1`–`250`) with a random `_s` parameter for `user_id=185082625%40N02` (`view_all=1`), then navigates via `window.location.replace(...)` after `2112ms`.
* **Local Context:** Because it lands on a specific result page and sort order rather than a single isolated item, surrounding photos remain browsable above and below the landing position.

## Links

* **Live Tool:** [https://ockfeld.github.io/flickr-shuffle/](https://ockfeld.github.io/flickr-shuffle/)
* **Author:** Också Stewart (`ockfeld`)