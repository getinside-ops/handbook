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

<GiSchema caption="600 × 150 px banner: safe zone and button.">
<svg viewBox="0 0 700 300" role="img" aria-label="600 × 150 px banner: safe zone and button." style="width:100%;height:auto;font-family:sans-serif">
<text x="350" y="28" text-anchor="middle" font-size="19" font-weight="700" fill="#0c0c09">600 px</text>
<text transform="translate(24 128) rotate(-90)" text-anchor="middle" font-size="19" font-weight="700" fill="#0c0c09">150 px</text>
<rect x="50" y="44" width="600" height="150" fill="#fff" stroke="#0c0c09" stroke-width="3"/>
<rect x="60" y="54" width="580" height="130" fill="none" stroke="#3b5bdb" stroke-width="2" stroke-dasharray="7 5"/>
<text x="84" y="130" font-size="32" font-weight="700" fill="#0c0c09">20€ off</text>
<rect x="462" y="92" width="170" height="44" fill="#f4f4f0" stroke="#55554f" stroke-width="2" stroke-dasharray="5 4"/><rect x="470" y="96" width="154" height="36" fill="#0c0c09"/><text x="547" y="121" text-anchor="middle" font-size="18" fill="#fff">Get the offer</text>
<line x1="50" y1="227" x2="76" y2="227" stroke="#3b5bdb" stroke-width="2.4" stroke-dasharray="6 4"/><text x="84" y="232" font-size="17" fill="#0c0c09">Safe zone 10 px</text><line x1="300" y1="227" x2="326" y2="227" stroke="#55554f" stroke-width="2.4" stroke-dasharray="6 4"/><text x="334" y="232" font-size="17" fill="#0c0c09">Button 44 px min.</text>
<text x="50" y="268" font-size="17" fill="#0c0c09">The whole banner is clickable (one URL)</text>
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
