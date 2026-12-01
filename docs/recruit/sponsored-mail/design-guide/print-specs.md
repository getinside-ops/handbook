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

<GiSchema caption="Format A6 : fond perdu, trait de coupe et zone tranquille (schéma indicatif, fond perdu agrandi).">
<svg viewBox="0 0 600 420" role="img" aria-label="Format A6 : fond perdu, trait de coupe et zone tranquille (schéma indicatif, fond perdu agrandi)." style="width:100%;height:auto;font-family:sans-serif">
<rect x="20" y="26" width="256" height="352" fill="#fcf758"/>
<rect x="36" y="42" width="224" height="320" fill="#fff" stroke="#0c0c09" stroke-width="3"/>
<rect x="52" y="58" width="192" height="288" fill="none" stroke="#0c0c09" stroke-width="2" stroke-dasharray="7 5"/>
<rect x="68" y="78" width="110" height="14" fill="#0c0c09"/><rect x="68" y="104" width="150" height="8" fill="#8a8a82"/><rect x="68" y="122" width="126" height="8" fill="#8a8a82"/>
<rect x="190" y="288" width="44" height="44" fill="#fff" stroke="#0c0c09" stroke-width="3"/><path d="M196 294h14v14h-14zM216 294h12v6h-12zM196 314h6v12h-6zM208 318h20v8h-20z" fill="#0c0c09"/>
<circle cx="28" cy="34" r="15" fill="#0c0c09"/><text x="28" y="40" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">1</text><circle cx="36" cy="200" r="15" fill="#0c0c09"/><text x="36" y="206" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">2</text><circle cx="52" cy="150" r="15" fill="#0c0c09"/><text x="52" y="156" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">3</text><circle cx="168" cy="310" r="15" fill="#0c0c09"/><text x="168" y="316" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">4</text>
<circle cx="312" cy="70" r="15" fill="#0c0c09"/><text x="312" y="76" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">1</text><text x="342" y="69" font-size="21" font-weight="700" fill="#0c0c09">Fond perdu : 2 mm</text><text x="342" y="92" font-size="18" fill="#3d3d38">fichier 109 × 152 mm</text><circle cx="312" cy="156" r="15" fill="#0c0c09"/><text x="312" y="162" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">2</text><text x="342" y="155" font-size="21" font-weight="700" fill="#0c0c09">Trait de coupe</text><text x="342" y="178" font-size="18" fill="#3d3d38">fini 105 × 148 mm</text><circle cx="312" cy="242" r="15" fill="#0c0c09"/><text x="312" y="248" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">3</text><text x="342" y="241" font-size="21" font-weight="700" fill="#0c0c09">Zone tranquille : 3 mm</text><text x="342" y="264" font-size="18" fill="#3d3d38">ni texte ni logo au-delà</text><circle cx="312" cy="328" r="15" fill="#0c0c09"/><text x="312" y="334" text-anchor="middle" font-size="18" font-weight="700" fill="#fff">4</text><text x="342" y="327" font-size="21" font-weight="700" fill="#0c0c09">QR code getinside</text><text x="342" y="350" font-size="18" fill="#3d3d38">14 × 14 mm minimum</text>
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
