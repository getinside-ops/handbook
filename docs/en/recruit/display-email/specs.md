---
title: Banner Specifications
description: "Formats, dimensions, file size and technical constraints for Display Email banners, for optimal rendering in Outlook, Gmail and Apple Mail. Includes animated GIF rules and design and mobile readability best practices."
keywords:
  - banner specifications
  - display email
  - 600x150 format
  - animated GIF
  - file size
  - mobile readability
---

# Banner Specifications

## Formats and constraints

| Format | Dimensions (W × H) | Typical placement |
| :--- | :--- | :--- |
| **Large Banner** (Leaderboard) | **600 × 150 px** *(sometimes 640 px)* | Header or core of email, the most impactful |
| **Block** (Rectangle) | **300 × 250 px** | Side column or footer of email |

| Criterion | Specification |
| :--- | :--- |
| **File Type** | JPG, PNG, or GIF |
| **Color Mode** | RGB |
| **Maximum Weight** | 150 KB, recommended < **80 KB** for fast loading on mobile |

<GiSchema caption="600 × 150 px banner: safe zone and clickable area.">
<svg viewBox="0 0 560 230" role="img" aria-label="600 × 150 px banner: safe zone and clickable area." style="width:100%;height:auto;max-width:560px;font:13px sans-serif">
<rect x="40" y="40" width="480" height="120" fill="#fff" stroke="#0c0c09" stroke-width="2"/>
<rect x="48" y="48" width="464" height="104" fill="none" stroke="#0c0c09" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="64" y="96" font-size="22" font-weight="700" fill="#0c0c09">20€ off</text>
<rect x="380" y="82" width="116" height="35" fill="#0c0c09"/><text x="438" y="104" text-anchor="middle" fill="#fff" font-size="13">Get the offer</text>
<path d="M40 28h480" stroke="#0c0c09"/><text x="280" y="22" text-anchor="middle" fill="#0c0c09">600 px</text>
<path d="M28 40v120" stroke="#0c0c09"/><text transform="translate(18 100) rotate(-90)" text-anchor="middle" fill="#0c0c09">150 px</text>
<g fill="#0c0c09"><text x="40" y="186">Whole banner clickable (one URL)</text><text x="40" y="206">Safe zone: 10 px · Button: 44 px tall min.</text></g>
</svg>
</GiSchema>

## Animated GIFs

:::warning First frame rule
Outlook 2007 to 2019 (Windows) only displays the first image. Put the main information and the Call-to-Action on the **first frame**.
:::

- **3 to 5 frames maximum**, for a simple loop and a light file.
- **Total duration of 2 to 4 seconds**, then stop on the frame carrying the offer and CTA.
- **No fast flashing**: it hurts readability.

| Client | Display |
| :--- | :--- |
| Gmail, Apple Mail, Yahoo, iOS/Android mobile, Outlook (web, Mac, mobile, new Outlook) | Full animation |
| Outlook 2021, 2024 and Microsoft 365 (Windows) | Full animation, unless Windows animations are turned off (first frame) |
| Outlook 2007 to 2019 (Windows) | First frame only |

## Design

:::tip White background: add a border
A banner with a white background blends into the email. Add a **1 px gray border** (`#cccccc`) around the visual.
:::

:::tip Mobile readability
On mobile, a 600 px banner is reduced to ~350 px wide. Avoid thin or small fonts: **recommended minimum 16 px**.
:::

## High-density (retina) screens

Export the banner at twice its display size, for example 1200 × 300 px for a 600 × 150 px banner. Display it at its nominal size. The image stays sharp on high-density screens. The maximum weight stays at 150 KB: compress accordingly.

## Safe zone and clickable area

- **Safe zone:** keep text and logo at least 10 px from the edges. Some mail clients crop slightly.
- **Clickable area:** the whole banner is clickable and points to the same destination URL. Do not place several links in one banner.
- **Button:** if the call-to-action is a button drawn in the image, make it at least 44 px tall so it stays easy to tap.

## Dark mode

Some mail clients invert or darken colors. To avoid an unreadable banner:

- use a PNG with a solid background rather than a transparent one;
- avoid black text on a transparent background;
- test the banner in light and dark mode before sending.

## Alternative text

Many mail clients block images by default. Provide a short alt text (60 characters maximum) that carries the offer, for example *"20€ off your first order"*. Without it, the banner appears empty.
