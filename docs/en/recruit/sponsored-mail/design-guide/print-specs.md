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

<GiSchema caption="A6 format: bleed, cut line and safe zone (indicative diagram, bleed enlarged).">
<svg viewBox="0 0 600 420" role="img" aria-label="A6 format: bleed, cut line and safe zone (indicative diagram, bleed enlarged)." style="width:100%;height:auto;font-family:sans-serif">
<rect x="20" y="26" width="256" height="352" fill="#fcf758"/>
<rect x="36" y="42" width="224" height="320" fill="#fff" stroke="#0c0c09" stroke-width="3"/>
<rect x="52" y="58" width="192" height="288" fill="none" stroke="#0c0c09" stroke-width="2" stroke-dasharray="7 5"/>
<rect x="68" y="78" width="110" height="14" fill="#0c0c09"/><rect x="68" y="104" width="150" height="8" fill="#8a8a82"/><rect x="68" y="122" width="126" height="8" fill="#8a8a82"/>
<rect x="190" y="288" width="44" height="44" fill="#fff" stroke="#0c0c09" stroke-width="3"/><path d="M196 294h14v14h-14zM216 294h12v6h-12zM196 314h6v12h-6zM208 318h20v8h-20z" fill="#0c0c09"/>
<circle cx="28" cy="34" r="15" fill="#0c0c09"/><text x="28" y="40" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">1</text><circle cx="36" cy="200" r="15" fill="#0c0c09"/><text x="36" y="206" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">2</text><circle cx="52" cy="150" r="15" fill="#0c0c09"/><text x="52" y="156" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">3</text><circle cx="168" cy="310" r="15" fill="#0c0c09"/><text x="168" y="316" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">4</text>
<circle cx="312" cy="70" r="15" fill="#0c0c09"/><text x="312" y="76" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">1</text><text x="342" y="69" font-size="21" font-weight="700" fill="#0c0c09">Bleed: 2 mm</text><text x="342" y="92" font-size="18" fill="#3d3d38">file 109 × 152 mm</text><circle cx="312" cy="156" r="15" fill="#0c0c09"/><text x="312" y="162" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">2</text><text x="342" y="155" font-size="21" font-weight="700" fill="#0c0c09">Cut line</text><text x="342" y="178" font-size="18" fill="#3d3d38">finished 105 × 148 mm</text><circle cx="312" cy="242" r="15" fill="#0c0c09"/><text x="312" y="248" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">3</text><text x="342" y="241" font-size="21" font-weight="700" fill="#0c0c09">Safe zone: 3 mm</text><text x="342" y="264" font-size="18" fill="#3d3d38">no text or logo beyond</text><circle cx="312" cy="328" r="15" fill="#0c0c09"/><text x="312" y="334" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">4</text><text x="342" y="327" font-size="21" font-weight="700" fill="#0c0c09">getinside QR code</text><text x="342" y="350" font-size="18" fill="#3d3d38">14 × 14 mm minimum</text>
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
