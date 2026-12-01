---
title: Technical Specifications
description: "Print technical specifications for Parcel insert materials: A5 and A6 formats, bleed, CMYK color mode, dynamic getinside QR code and proof (BAT) checklist."
keywords:
  - technical specifications
  - parcel inserts
  - bleed
  - CMYK
  - dynamic QR code
  - samples
---

# Technical Specifications

The constraints to respect for quality printing and high-performance tracking.

::: tip In short
- CMYK file (FOGRA39), 300 DPI, **2 mm bleed**, **3 mm safe zone**.
- getinside `.svg` QR code mandatory, **14 × 14 mm minimum**, one per delivering brand.
- 250 to 300 g/m² matte or semi-matte coated paper, no lamination.
:::

## Paper Formats

| Format | Finished (cut) | File (with bleed) | Safe zone |
| :--- | :--- | :--- | :--- |
| **A5** | 148 × 210 mm | **152 × 214 mm** | 3 mm internal |
| **A6** | 105 × 148 mm | **109 × 152 mm** | 3 mm internal |

- **Bleed: 2 mm mandatory.** Image or colored background extends 2 mm outside the finished format, on all four sides. Without it, a white border appears after cutting.
- **Safe zone: 3 mm.** No text, logo, or important element less than 3 mm from the inner edge, or it risks being cropped.

<GiSchema caption="A6 format front and back: bleed, cut line, safe zone and reserved areas, to scale.">
<svg viewBox="0 0 660 480" role="img" aria-label="A6 format front and back: bleed, cut line, safe zone and reserved areas, to scale." style="width:100%;height:auto;font-family:sans-serif"><defs><pattern id="hp" width="6" height="6" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="6" height="6" fill="#fff"/><line x1="0" y1="0" x2="0" y2="6" stroke="#e5484d" stroke-width="2.4" opacity=".55"/></pattern></defs>
<rect x="30" y="20" width="261.6" height="364.8" fill="url(#hp)" stroke="#e5484d" stroke-width="1.2"/><rect x="34.8" y="24.8" width="252.0" height="355.2" fill="#fff"/><rect x="30" y="20" width="143.40000000000003" height="364.8" fill="#fcf758"/><text x="104.10000000000001" y="202.4" text-anchor="middle" font-size="20" font-weight="700" fill="#0c0c09">Visual</text><text x="186.0" y="94.8" font-size="22" font-weight="700" fill="#0c0c09">Your</text><text x="186.0" y="118.8" font-size="22" font-weight="700" fill="#0c0c09">hook</text><rect x="186.0" y="130.8" width="40" height="4" fill="#0c0c09"/><rect x="48.8" y="310.0" width="138.60000000000002" height="34" fill="#0c0c09"/><text x="118.10000000000001" y="332.0" text-anchor="middle" font-size="16" font-weight="700" fill="#fff">20€ off</text><rect x="34.8" y="24.8" width="252.0" height="355.2" fill="none" stroke="#0c0c09" stroke-width="1.6" stroke-dasharray="6 4"/><rect x="42.0" y="32.0" width="237.6" height="340.8" fill="none" stroke="#3b5bdb" stroke-width="1.6" stroke-dasharray="6 4"/><rect x="350" y="20" width="261.6" height="364.8" fill="url(#hp)" stroke="#e5484d" stroke-width="1.2"/><rect x="354.8" y="24.8" width="252.0" height="355.2" fill="#fff"/><rect x="370.0" y="42.0" width="120" height="12" fill="#0c0c09"/><rect x="370.0" y="64.0" width="221.6" height="7" fill="#b9b9b0"/><rect x="370.0" y="80.0" width="197.6" height="7" fill="#b9b9b0"/><rect x="370.0" y="96.0" width="167.6" height="7" fill="#b9b9b0"/><rect x="368.0" y="279.2" width="41.6" height="41.6" fill="#f4f4f0" stroke="#55554f" stroke-width="1.5" stroke-dasharray="4 3"/><rect x="372.0" y="283.2" width="33.6" height="33.6" fill="#0c0c09"/><text x="415.6" y="309.2" font-size="16" fill="#0c0c09">QR code</text><rect x="364.0" y="326.8" width="233.6" height="40" fill="#f4f4f0" stroke="#55554f" stroke-width="1.5" stroke-dasharray="4 3"/><text x="480.8" y="351.8" text-anchor="middle" font-size="16" fill="#0c0c09">Legal mentions</text><rect x="354.8" y="24.8" width="252.0" height="355.2" fill="none" stroke="#0c0c09" stroke-width="1.6" stroke-dasharray="6 4"/><rect x="362.0" y="32.0" width="237.6" height="340.8" fill="none" stroke="#3b5bdb" stroke-width="1.6" stroke-dasharray="6 4"/>
<text x="160.8" y="410.8" text-anchor="middle" font-size="19" font-weight="700" fill="#0c0c09">Front</text><text x="480.8" y="410.8" text-anchor="middle" font-size="19" font-weight="700" fill="#0c0c09">Back</text>
<rect x="30" y="436" width="26" height="14" fill="url(#hp)" stroke="#e5484d" stroke-width="1.2"/><text x="64" y="448" font-size="17" fill="#0c0c09">Bleed 2 mm</text><line x1="230" y1="443" x2="256" y2="443" stroke="#0c0c09" stroke-width="2.4" stroke-dasharray="6 4"/><text x="264" y="448" font-size="17" fill="#0c0c09">Cut</text><line x1="330" y1="443" x2="356" y2="443" stroke="#3b5bdb" stroke-width="2.4" stroke-dasharray="6 4"/><text x="364" y="448" font-size="17" fill="#0c0c09">Safe zone 3 mm</text><line x1="30" y1="469" x2="56" y2="469" stroke="#55554f" stroke-width="2.4" stroke-dasharray="6 4"/><text x="64" y="474" font-size="17" fill="#0c0c09">Reserved areas</text>
</svg>
</GiSchema>

## Files & Colorimetry

| Criterion | Specification |
| :--- | :--- |
| **File format** | PDF/X vector (PDF/X-4 recommended). JPG or PNG accepted. |
| **Fonts** | Embedded or converted to outlines (a missing font is substituted). |
| **Resolution** | **300 DPI minimum** |
| **Raster dimensions** | A6: 1,287 × 1,795 px min · A5: 1,795 × 2,528 px min |
| **Color mode** | **CMYK mandatory** (no RGB) |
| **ICC Profile** | Coated FOGRA39 |
| **Ink coverage** | **Maximum 300%** |

:::tip Tip: deep black
Solid areas (large black backgrounds): **C30% M30% Y30% K100%**. Fine texts and small characters: **K100% only**, to avoid shifting during printing.
:::

## Paper

- **Weight:** 250 to 300 g/m²
- **Type:** matte coated or semi-matte coated
- **Certification:** FSC or PEFC
- **Lamination:** no, it makes QR codes less readable

:::info Environmental certification
- **getinside handles your printing:** the certification notice and the FSC and Imprim'vert logos appear on the flyer (exact text and logos: [legal notices](./legal#universal-notices)).
- **You manage your own printing:** only the **getinside logo** is required.
:::

## getinside QR Code

:::danger Proprietary QR code mandatory
You **cannot** use a QR code you generated yourself: integrate the **`.svg`** file provided by the getinside platform. It certifies distribution, enables real-time monitoring, and activates your dashboard.
:::

- **Minimum size: 14 × 14 mm** for an A6 (below this, not readable by all smartphones), larger on bigger formats. White background, black modules. Repeated on each face (recommended for an insert, not mandatory), each QR code meets this size.
- **One QR code per delivering brand:** do not mix them. The `.svg` is in your workspace once the brand has approved your proposal.
- **Dynamic:** the URL is not engraved in the pattern. Change the landing page from the platform, even after printing, to correct an error or extend an offer.
- **Tracking:** getinside measures scans. To track **sales** in Google Analytics, add UTMs, for example `mysite.com?utm_source=getinside&utm_medium=sponsored-mail&utm_campaign=spring`, and a **unique promo code** per delivering brand.

## Proof (BAT) Checklist

To check before each submission:

1. Bleed **+2 mm**, safe zone **-3 mm**.
2. **CMYK (FOGRA39)**, ≥ **300 DPI**, ink coverage ≤ **300%**.
3. getinside `.svg` QR code, **14 × 14 mm** minimum, one per delivering brand.
4. Universal [legal notices](./legal) (brand ID, Triman, getinside logo, T&Cs, FSC/Imprim'vert notice if getinside handles printing) and sector-specific ones if applicable.
5. **Landing page** tested on mobile: loads in < 3 s, a single call to action ([see](./best-practices#the-post-scan-landing-page)).
6. **Unique promo code** per delivering brand, active from the start of delivery.
7. **Redirect URLs** set up on the platform.
