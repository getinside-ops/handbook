---
title: Spécifications Bannières
description: "Formats, dimensions, poids et contraintes techniques des bannières Display Email pour un affichage optimal sur Outlook, Gmail et Apple Mail. Inclut les règles sur les GIF animés et les bonnes pratiques de design et de lisibilité mobile."
keywords:
  - spécifications bannières
  - display email
  - formats 600x150
  - GIF animé
  - poids d'image
  - lisibilité mobile
---

# Spécifications Bannières

## Formats et contraintes

| Format | Dimensions (L × H) | Emplacement typique |
| :--- | :--- | :--- |
| **Bannière Large** (Leaderboard) | **600 × 150 px** *(parfois 640 px)* | Header ou cœur de mail, le plus impactant |
| **Pavé** (Rectangle) | **300 × 250 px** | Colonne latérale ou pied de mail |

| Critère | Spécification |
| :--- | :--- |
| **Type de fichier** | JPG, PNG ou GIF |
| **Mode colorimétrique** | RVB |
| **Poids maximum** | 150 Ko, recommandé < **80 Ko** pour un chargement rapide sur mobile |

<GiSchema caption="Bannière 600 × 150 px : zone de sécurité et zone cliquable.">
<svg viewBox="0 0 560 230" role="img" aria-label="Bannière 600 × 150 px : zone de sécurité et zone cliquable." style="width:100%;height:auto;max-width:560px;font:13px sans-serif">
<rect x="40" y="40" width="480" height="120" fill="#fff" stroke="#0c0c09" stroke-width="2"/>
<rect x="48" y="48" width="464" height="104" fill="none" stroke="#0c0c09" stroke-width="1.5" stroke-dasharray="5 4"/>
<text x="64" y="96" font-size="22" font-weight="700" fill="#0c0c09">20 € offerts</text>
<rect x="380" y="82" width="116" height="35" fill="#0c0c09"/><text x="438" y="104" text-anchor="middle" fill="#fff" font-size="13">J'en profite</text>
<path d="M40 28h480" stroke="#0c0c09"/><text x="280" y="22" text-anchor="middle" fill="#0c0c09">600 px</text>
<path d="M28 40v120" stroke="#0c0c09"/><text transform="translate(18 100) rotate(-90)" text-anchor="middle" fill="#0c0c09">150 px</text>
<g fill="#0c0c09"><text x="40" y="186">Bannière entière cliquable (une seule URL)</text><text x="40" y="206">Zone de sécurité : 10 px · Bouton : 44 px de haut min.</text></g>
</svg>
</GiSchema>

## GIF animés

:::warning Règle de la première frame
Outlook 2007 à 2019 (Windows) n'affiche que la première image. Placez l'information principale et le Call-to-Action sur la **première frame**.
:::

- **3 à 5 frames maximum**, pour une boucle simple et un fichier léger.
- **Durée totale de 2 à 4 secondes**, puis arrêt sur la frame qui porte l'offre et le CTA.
- **Pas de clignotement rapide** : il dégrade la lisibilité.

| Client | Affichage |
| :--- | :--- |
| Gmail, Apple Mail, Yahoo, mobiles iOS/Android, Outlook (web, Mac, mobile, nouvel Outlook) | Animation complète |
| Outlook 2021, 2024 et Microsoft 365 (Windows) | Animation complète, sauf animations Windows désactivées (première frame) |
| Outlook 2007 à 2019 (Windows) | Première frame uniquement |

## Design

:::tip Fond blanc : ajoutez une bordure
Une bannière à fond blanc se fond dans l'email. Ajoutez une **bordure grise de 1 px** (`#cccccc`) autour du visuel.
:::

:::tip Lisibilité mobile
Sur mobile, une bannière 600 px est réduite à ~350 px de large. Évitez les polices fines ou petites : **minimum recommandé 16 px**.
:::

## Écrans haute densité (retina)

Exportez la bannière au double de sa taille d'affichage, par exemple 1200 × 300 px pour une bannière de 600 × 150 px. Affichez-la à la taille nominale. L'image reste nette sur les écrans haute densité. Le poids maximum reste de 150 Ko : compressez en conséquence.

## Zone de sécurité et zone cliquable

- **Zone de sécurité :** gardez le texte et le logo à au moins 10 px des bords. Certains clients mail recadrent légèrement.
- **Zone cliquable :** toute la bannière est cliquable et renvoie vers la même URL de destination. Ne placez pas plusieurs liens dans une même bannière.
- **Bouton :** si le call-to-action est un bouton dessiné dans l'image, faites-le d'au moins 44 px de haut pour qu'il reste lisible au doigt.

## Mode sombre

Certains clients mail inversent ou assombrissent les couleurs. Pour éviter une bannière illisible :

- utilisez un PNG avec fond plein plutôt qu'un fond transparent ;
- évitez le texte noir sur fond transparent ;
- testez la bannière en mode clair et en mode sombre avant l'envoi.

## Texte alternatif

Beaucoup de clients mail bloquent les images par défaut. Fournissez un texte alternatif court (60 caractères maximum) qui porte l'offre, par exemple *« 20 € offerts sur votre première commande »*. Sans lui, la bannière apparaît vide.
