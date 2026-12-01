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

<GiSchema caption="Format A6 recto et verso : fond perdu, trait de coupe, zone tranquille et zones réservées, à l'échelle.">
<svg viewBox="0 0 660 480" role="img" aria-label="Format A6 recto et verso : fond perdu, trait de coupe, zone tranquille et zones réservées, à l'échelle." style="width:100%;height:auto;font-family:sans-serif"><defs><pattern id="hp" width="6" height="6" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="6" height="6" fill="#fff"/><line x1="0" y1="0" x2="0" y2="6" stroke="#e5484d" stroke-width="2.4" opacity=".55"/></pattern></defs>
<rect x="30" y="20" width="261.6" height="364.8" fill="url(#hp)" stroke="#e5484d" stroke-width="1.2"/><rect x="34.8" y="24.8" width="252.0" height="355.2" fill="#fff"/><rect x="30" y="20" width="143.40000000000003" height="364.8" fill="#fcf758"/><text x="104.10000000000001" y="202.4" text-anchor="middle" font-size="20" font-weight="700" fill="#0c0c09">Visuel</text><text x="186.0" y="94.8" font-size="22" font-weight="700" fill="#0c0c09">Votre</text><text x="186.0" y="118.8" font-size="22" font-weight="700" fill="#0c0c09">accroche</text><rect x="186.0" y="130.8" width="40" height="4" fill="#0c0c09"/><rect x="48.8" y="310.0" width="138.60000000000002" height="34" fill="#0c0c09"/><text x="118.10000000000001" y="332.0" text-anchor="middle" font-size="16" font-weight="700" fill="#fff">20 € offerts</text><rect x="34.8" y="24.8" width="252.0" height="355.2" fill="none" stroke="#0c0c09" stroke-width="1.6" stroke-dasharray="6 4"/><rect x="42.0" y="32.0" width="237.6" height="340.8" fill="none" stroke="#3b5bdb" stroke-width="1.6" stroke-dasharray="6 4"/><rect x="350" y="20" width="261.6" height="364.8" fill="url(#hp)" stroke="#e5484d" stroke-width="1.2"/><rect x="354.8" y="24.8" width="252.0" height="355.2" fill="#fff"/><rect x="370.0" y="42.0" width="120" height="12" fill="#0c0c09"/><rect x="370.0" y="64.0" width="221.6" height="7" fill="#b9b9b0"/><rect x="370.0" y="80.0" width="197.6" height="7" fill="#b9b9b0"/><rect x="370.0" y="96.0" width="167.6" height="7" fill="#b9b9b0"/><rect x="368.0" y="279.2" width="41.6" height="41.6" fill="#f4f4f0" stroke="#55554f" stroke-width="1.5" stroke-dasharray="4 3"/><rect x="372.0" y="283.2" width="33.6" height="33.6" fill="#0c0c09"/><text x="415.6" y="309.2" font-size="16" fill="#0c0c09">QR code</text><rect x="364.0" y="326.8" width="233.6" height="40" fill="#f4f4f0" stroke="#55554f" stroke-width="1.5" stroke-dasharray="4 3"/><text x="480.8" y="351.8" text-anchor="middle" font-size="16" fill="#0c0c09">Mentions légales</text><rect x="354.8" y="24.8" width="252.0" height="355.2" fill="none" stroke="#0c0c09" stroke-width="1.6" stroke-dasharray="6 4"/><rect x="362.0" y="32.0" width="237.6" height="340.8" fill="none" stroke="#3b5bdb" stroke-width="1.6" stroke-dasharray="6 4"/>
<text x="160.8" y="410.8" text-anchor="middle" font-size="19" font-weight="700" fill="#0c0c09">Recto</text><text x="480.8" y="410.8" text-anchor="middle" font-size="19" font-weight="700" fill="#0c0c09">Verso</text>
<rect x="30" y="436" width="26" height="14" fill="url(#hp)" stroke="#e5484d" stroke-width="1.2"/><text x="64" y="448" font-size="17" fill="#0c0c09">Fond perdu 2 mm</text><line x1="230" y1="443" x2="256" y2="443" stroke="#0c0c09" stroke-width="2.4" stroke-dasharray="6 4"/><text x="264" y="448" font-size="17" fill="#0c0c09">Coupe</text><line x1="330" y1="443" x2="356" y2="443" stroke="#3b5bdb" stroke-width="2.4" stroke-dasharray="6 4"/><text x="364" y="448" font-size="17" fill="#0c0c09">Zone tranquille 3 mm</text><line x1="30" y1="469" x2="56" y2="469" stroke="#55554f" stroke-width="2.4" stroke-dasharray="6 4"/><text x="64" y="474" font-size="17" fill="#0c0c09">Zones réservées</text>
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
