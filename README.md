# Bimo 360° : segmentation des clients

Projet de groupe, module *Communication 360° & Content Marketing*, ESITH, 2026.

## La question

Bimo (Mondelez) veut savoir qui sont ses clients et comment adapter ses messages à chaque groupe, au lieu d'envoyer la même campagne à tous.

## Les données

2 216 clients décrits par leur profil (âge, revenu, enfants, éducation), leurs achats par catégorie (crackers, biscuits, gaufrettes, chips, cookies, barres de céréales), leurs canaux d'achat et leurs réponses aux campagnes passées. Il s'agit d'un jeu de données marketing adapté au cas Bimo. Après retrait de 13 revenus aberrants : **2 203 clients**.

## La démarche

1. **Préparation** : âge, dépense totale, nombre total d'achats, campagnes acceptées, nombre d'enfants.
2. **Exploration** : distributions, lien revenu × dépenses, matrice de corrélation.
3. **Segmentation K-Means** : variables standardisées, choix du nombre de groupes par la méthode du coude et le score de silhouette, k = 4.
4. **Visualisation** : ACP pour projeter les segments sur 2 axes.
5. **Export** vers Power BI pour le tableau de bord.

## Les 4 segments

| Segment | Clients | Revenu moyen (MAD) | Dépense moyenne | Achats | Campagnes acceptées | Enfants |
|---|---|---|---|---|---|---|
| 0 | 752 | 664 365 | 1 017 | 19 | 0 | 1 |
| 1 | 783 | 335 787 | 136 | 7 | 0 | 1 |
| 2 | 251 | 787 606 | 1 570 | 20 | 2 | 0 |
| 3 | 417 | 418 700 | 166 | 7 | 0 | 2 |

Le segment 2, le plus petit, est le plus rentable et le seul qui répond aux campagnes. Les segments 1 et 3, à revenu modeste, achètent peu : ils demandent des offres de prix et des formats familiaux plutôt que des campagnes classiques.

## Le produit : Bimo Hero

La segmentation a servi de base à une étude 360° (diagnostic du marché, personas, social listening, enquête auprès de 224 répondants, stratégie). L'enquête montre que le frein à l'achat n'est pas le prix mais la confiance : le frein santé (additifs, sucre) pèse 4,9 fois plus que le prix, et 91 % des répondants paieraient plus cher pour un goûter plus sain.

D'où le produit proposé : **Bimo Hero**, des cookies à l'avoine complète, avec 30 % de sucre raffiné en moins, sans conservateurs, dans un paquet à fenêtre transparente qui montre le biscuit. Quatre saveurs (Choco Oat, Coconut, Cranberry Oat, Vanilla), une couleur par saveur, à 7–8 MAD.

![Gamme Bimo Hero](figures/bimo_hero_gamme.jpg)

**La campagne « La Rentrée des Héros »** : stand expérientiel chez Marjane, posts et stories Instagram en darija, affichage urbain, vidéos, puis une séquence d'e-mails de bienvenue jusqu'à l'offre de lancement.

![Campagne Bimo Hero](figures/bimo_hero_campagne.jpg)

## Lancer le notebook

```bash
pip install -r requirements.txt
jupyter notebook bimo_segmentation.ipynb
```

**Outils** : Python (pandas, scikit-learn, seaborn, matplotlib), Power BI.
