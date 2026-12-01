---
title: Spécifications Techniques
description: "Spécifications techniques d'impression des supports d'Insertion colis : formats A5 et A6, fond perdu, colorimétrie CMJN, QR code getinside dynamique et check-list BAT."
keywords:
  - spécifications techniques
  - insertion colis
  - fond perdu
  - CMJN
  - QR code dynamique
  - échantillons
---

# Spécifications Techniques

Les contraintes à respecter pour une impression de qualité et un tracking performant.

::: tip En bref
- Fichier CMJN (FOGRA39), 300 DPI, **2 mm de fond perdu**, **3 mm de zone tranquille**.
- QR code getinside `.svg` obligatoire, **14 × 14 mm minimum**, un par marque qui diffuse.
- Papier 250 à 300 g/m² couché mat ou demi-mat, sans pelliculage.
:::

## Formats Papier

| Format | Fini (découpé) | Fichier (avec fond perdu) | Zone tranquille |
| :--- | :--- | :--- | :--- |
| **A5** | 148 × 210 mm | **152 × 214 mm** | 3 mm internes |
| **A6** | 105 × 148 mm | **109 × 152 mm** | 3 mm internes |

- **Fond perdu : 2 mm obligatoire.** Image ou fond coloré débordent de 2 mm à l'extérieur du format fini, sur les quatre côtés. Sans cela, un liseré blanc apparaît après découpe.
- **Zone tranquille : 3 mm.** Aucun texte, logo ou élément important à moins de 3 mm du bord intérieur, sous peine de rognage.

<GiSchema caption="Format A6 recto et verso, à l'échelle : fond perdu, coupe, zone tranquille et zones réservées.">
<svg viewBox="0 0 640 434" role="img" aria-label="Format A6 recto et verso, à l'échelle : fond perdu, coupe, zone tranquille et zones réservées." style="width:100%;height:auto;font-family:Inter,Helvetica,Arial,sans-serif"><defs><pattern id="hf" width="5" height="5" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="5" height="5" fill="#fdecef"/><line x1="0" y1="0" x2="0" y2="5" stroke="#ee8fa0" stroke-width="1.6"/></pattern></defs>
<rect x="30" y="16" width="239.80000000000004" height="334.40000000000003" fill="url(#hf)" stroke="#ee8fa0" stroke-width="1"/><rect x="34.4" y="20.4" width="231.00000000000003" height="325.6" fill="#fff"/><rect x="30" y="16" width="239.80000000000004" height="167.20000000000002" fill="#fbf0a8"/><rect x="115.9" y="48.4" width="68" height="84" rx="6" fill="#fff" stroke="#d9d4c0"/><text x="149.9" y="86.4" text-anchor="middle" font-size="14" font-weight="800" fill="#1d2330">Marque</text><text x="50.4" y="217.20000000000002" font-size="16" fill="#1d2330" font-weight="800" text-anchor="start">Votre accroche</text><text x="50.4" y="237.20000000000002" font-size="16" fill="#1d2330" font-weight="800" text-anchor="start">en une phrase</text><rect x="50.4" y="247.20000000000002" width="24" height="2.5" fill="#1f7a4d"/><rect x="44.4" y="300.0" width="211.00000000000003" height="30" rx="5" fill="#1f7a4d"/><text x="149.9" y="319.0" font-size="10" fill="#fff" font-weight="700" text-anchor="middle">20 € offerts</text><rect x="34.4" y="20.4" width="231.00000000000003" height="325.6" fill="none" stroke="#8a8f98" stroke-width="1" stroke-dasharray="4 3"/><rect x="41.0" y="27.0" width="217.80000000000004" height="312.40000000000003" fill="none" stroke="#5b6fd6" stroke-width="1" stroke-dasharray="4 3"/><rect x="350" y="16" width="239.80000000000004" height="334.40000000000003" fill="url(#hf)" stroke="#ee8fa0" stroke-width="1"/><rect x="354.4" y="20.4" width="231.00000000000003" height="325.6" fill="#fff"/><circle cx="376.4" cy="44.4" r="6" fill="#fcf758"/><text x="387.4" y="47.4" font-size="9" fill="#1d2330" font-weight="700" text-anchor="start">Marque</text><text x="368.4" y="74.4" font-size="11" fill="#1d2330" font-weight="800" text-anchor="start">Votre accroche</text><text x="368.4" y="90.4" font-size="7" fill="#6b7280" font-weight="400" text-anchor="start">Un message court et clair,</text><text x="368.4" y="99.4" font-size="7" fill="#6b7280" font-weight="400" text-anchor="start">avec une seule action.</text><rect x="366.4" y="238.59999999999997" width="38.800000000000004" height="38.800000000000004" fill="none" stroke="#8a8f98" stroke-width="1" stroke-dasharray="3 2"/><rect x="370.4" y="242.59999999999997" width="30.800000000000004" height="30.800000000000004" fill="#fff"/><rect x="370.4" y="242.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="370.4" y="246.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="370.4" y="249.4" width="3.4" height="3.4" fill="#1d2330"/><rect x="370.4" y="263.1" width="3.4" height="3.4" fill="#1d2330"/><rect x="370.4" y="266.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="370.4" y="270.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="373.8" y="242.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="373.8" y="246.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="373.8" y="249.4" width="3.4" height="3.4" fill="#1d2330"/><rect x="373.8" y="252.9" width="3.4" height="3.4" fill="#1d2330"/><rect x="373.8" y="256.3" width="3.4" height="3.4" fill="#1d2330"/><rect x="373.8" y="263.1" width="3.4" height="3.4" fill="#1d2330"/><rect x="373.8" y="266.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="373.8" y="270.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="377.2" y="242.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="377.2" y="246.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="377.2" y="249.4" width="3.4" height="3.4" fill="#1d2330"/><rect x="377.2" y="256.3" width="3.4" height="3.4" fill="#1d2330"/><rect x="377.2" y="263.1" width="3.4" height="3.4" fill="#1d2330"/><rect x="377.2" y="266.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="377.2" y="270.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="380.7" y="246.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="380.7" y="252.9" width="3.4" height="3.4" fill="#1d2330"/><rect x="380.7" y="259.7" width="3.4" height="3.4" fill="#1d2330"/><rect x="380.7" y="266.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="380.7" y="270.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="384.1" y="246.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="384.1" y="249.4" width="3.4" height="3.4" fill="#1d2330"/><rect x="384.1" y="256.3" width="3.4" height="3.4" fill="#1d2330"/><rect x="384.1" y="259.7" width="3.4" height="3.4" fill="#1d2330"/><rect x="384.1" y="270.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="387.5" y="246.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="387.5" y="249.4" width="3.4" height="3.4" fill="#1d2330"/><rect x="387.5" y="252.9" width="3.4" height="3.4" fill="#1d2330"/><rect x="387.5" y="256.3" width="3.4" height="3.4" fill="#1d2330"/><rect x="387.5" y="263.1" width="3.4" height="3.4" fill="#1d2330"/><rect x="387.5" y="270.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="390.9" y="242.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="390.9" y="246.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="390.9" y="249.4" width="3.4" height="3.4" fill="#1d2330"/><rect x="390.9" y="252.9" width="3.4" height="3.4" fill="#1d2330"/><rect x="390.9" y="266.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="394.4" y="242.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="394.4" y="246.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="394.4" y="249.4" width="3.4" height="3.4" fill="#1d2330"/><rect x="394.4" y="252.9" width="3.4" height="3.4" fill="#1d2330"/><rect x="394.4" y="270.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="397.8" y="242.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="397.8" y="246.0" width="3.4" height="3.4" fill="#1d2330"/><rect x="397.8" y="249.4" width="3.4" height="3.4" fill="#1d2330"/><rect x="397.8" y="252.9" width="3.4" height="3.4" fill="#1d2330"/><rect x="397.8" y="256.3" width="3.4" height="3.4" fill="#1d2330"/><rect x="397.8" y="259.7" width="3.4" height="3.4" fill="#1d2330"/><rect x="397.8" y="263.1" width="3.4" height="3.4" fill="#1d2330"/><rect x="397.8" y="266.6" width="3.4" height="3.4" fill="#1d2330"/><rect x="397.8" y="270.0" width="3.4" height="3.4" fill="#1d2330"/><text x="415.2" y="264.59999999999997" font-size="8" fill="#1d2330" font-weight="700" text-anchor="start">QR code</text><text x="415.2" y="275.59999999999997" font-size="6.5" fill="#6b7280" font-weight="400" text-anchor="start">14 × 14 mm min.</text><rect x="363.0" y="287.4" width="213.80000000000004" height="48" fill="#f1f2f4" stroke="#8a8f98" stroke-dasharray="3 2"/><text x="369.0" y="299.4" font-size="5.5" fill="#6b7280" font-weight="400" text-anchor="start">Mentions légales</text><text x="369.0" y="307.4" font-size="5.5" fill="#6b7280" font-weight="400" text-anchor="start">(marque, Triman, logo getinside,</text><text x="369.0" y="315.4" font-size="5.5" fill="#6b7280" font-weight="400" text-anchor="start">CGV, certification)</text><rect x="354.4" y="20.4" width="231.00000000000003" height="325.6" fill="none" stroke="#8a8f98" stroke-width="1" stroke-dasharray="4 3"/><rect x="361.0" y="27.0" width="217.80000000000004" height="312.40000000000003" fill="none" stroke="#5b6fd6" stroke-width="1" stroke-dasharray="4 3"/>
<text x="149.90000000000003" y="374.40000000000003" font-size="15" fill="#1d2330" font-weight="700" text-anchor="middle">Recto</text><text x="469.90000000000003" y="374.40000000000003" font-size="15" fill="#1d2330" font-weight="700" text-anchor="middle">Verso</text>
<rect x="30" y="395.40000000000003" width="20" height="11" fill="url(#hc)" stroke="#ee8fa0"/><text x="57" y="406.40000000000003" font-size="13" fill="#6b7280">Fond perdu 2 mm</text><line x1="180" y1="401.40000000000003" x2="200" y2="401.40000000000003" stroke="#8a8f98" stroke-width="1.6" stroke-dasharray="4 3"/><text x="207" y="406.40000000000003" font-size="13" fill="#6b7280">Coupe</text><line x1="265" y1="401.40000000000003" x2="285" y2="401.40000000000003" stroke="#5b6fd6" stroke-width="1.6" stroke-dasharray="4 3"/><text x="292" y="406.40000000000003" font-size="13" fill="#6b7280">Zone tranquille 3 mm</text><line x1="450" y1="401.40000000000003" x2="470" y2="401.40000000000003" stroke="#8a8f98" stroke-width="1.6" stroke-dasharray="4 3"/><text x="477" y="406.40000000000003" font-size="13" fill="#6b7280">Zones réservées</text>
</svg>
</GiSchema>

## Fichiers & Colorimétrie

| Critère | Spécification |
| :--- | :--- |
| **Format de fichier** | PDF/X vectoriel (PDF/X-4 recommandé). JPG ou PNG acceptés. |
| **Polices** | Incorporées ou vectorisées (sinon la police manquante est remplacée). |
| **Résolution** | **300 DPI minimum** |
| **Dimensions matricielles** | A6 : 1 287 × 1 795 px min · A5 : 1 795 × 2 528 px min |
| **Mode colorimétrique** | **CMJN obligatoire** (pas de RVB) |
| **Profil ICC** | Coated FOGRA39 |
| **Taux d'encrage** | **Maximum 300%** |

:::tip Astuce : noir profond
Aplats (fonds noirs larges) : **C30% M30% J30% N100%**. Textes fins et petits caractères : **N100% seul**, pour éviter le décalage à l'impression.
:::

## Papier

- **Grammage :** 250 à 300 g/m²
- **Type :** couché mat ou couché demi-mat
- **Certification :** FSC ou PEFC
- **Pelliculage :** non, il rend les QR codes moins lisibles

:::info Certification environnementale
- **getinside réalise l'impression :** la mention de certification et les logos FSC et Imprim'vert figurent sur le flyer (texte exact et logos : [mentions légales](./legal#mentions-universelles)).
- **Vous gérez votre impression :** seul le **logo getinside** est requis.
:::

## QR Code getinside

:::danger QR code propriétaire obligatoire
Vous **ne pouvez pas** utiliser un QR code généré par vos soins : intégrez le fichier **`.svg`** fourni par la plateforme getinside. Il certifie la distribution, permet le suivi en temps réel et active votre tableau de bord.
:::

- **Taille minimum : 14 × 14 mm** pour un A6 (en dessous, il n'est pas lisible par tous les smartphones), à augmenter avec le format. Fond blanc, modules noirs. Répété sur chaque face (recommandé pour un insert, non obligatoire), chaque QR code respecte cette taille.
- **Un QR code par marque qui diffuse :** ne les mélangez pas. Le `.svg` est dans votre espace dès que la marque a validé votre proposition.
- **Dynamique :** l'URL n'est pas gravée dans le motif. Modifiez la landing page depuis la plateforme, même après impression, pour corriger une erreur ou prolonger une offre.
- **Tracking :** getinside mesure les scans. Pour suivre les **ventes** dans Google Analytics, ajoutez des UTM, par exemple `monsite.com?utm_source=getinside&utm_medium=sponsored-mail&utm_campaign=printemps`, et un **code promo unique** par marque qui diffuse.

## Checklist BAT

À vérifier avant chaque soumission :

1. Fond perdu **+2 mm**, zone tranquille **-3 mm**.
2. **CMJN (FOGRA39)**, ≥ **300 DPI**, encrage ≤ **300%**.
3. QR code `.svg` getinside, **14 × 14 mm** minimum, un par marque qui diffuse.
4. [Mentions légales](./legal) universelles (marque, Triman, logo getinside, CGV, certification FSC/Imprim'vert si getinside imprime) et sectorielles si applicable.
5. **Landing page** testée sur mobile : chargement < 3 s, un seul appel à l'action ([voir](./best-practices#la-landing-page-post-scan)).
6. **Code promo unique** par marque qui diffuse, actif dès le début de la diffusion.
7. **URLs de redirection** configurées sur la plateforme.
