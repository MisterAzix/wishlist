---
title: "Nom du produit"
url: "https://example.com/produit"
image: null
price: null
currency: "EUR"
category: "Autres"
status: wanted
---

Copier ce fichier dans `src/content/products/` avec un nom stable et unique.
Remplacer les exemples par les données du produit. `price` désigne le prix initial
hors promotion ; si aucune promotion n'est affichée, utiliser le prix normal du
produit seul. Ne pas confondre avec un prix de pack ou un tarif conseillé fabricant.
`null` indique une information
manquante. Une photo locale utilise un chemin tel que `/images/mon-produit.webp`.
Les champs facultatifs `imageSource` et `priceCheckedAt` conservent la provenance
de l'image et la date du prix au format `YYYY-MM-DD`.

`status` vaut `wanted` pour une envie, `purchased` pour un achat confirmé ou
`archived` pour une envie mise de côté. Les archives restent dans le dépôt et
ne sont pas affichées sur le site.
