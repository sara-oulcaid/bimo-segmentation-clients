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

## L'enquête consommateurs : 226 réponses, analysées statistiquement

La segmentation a fait émerger une hypothèse : un parent qui a les moyens achète peu, non pas à cause du prix, mais par méfiance envers les biscuits industriels. Une enquête en ligne (16 questions, 31 mai – 11 juin 2026, **226 réponses**) a servi à la tester avant de concevoir le produit.

| | Hypothèse | Test | Résultat |
|---|---|---|---|
| H1 | Le frein santé est plus cité que le prix | McNemar | ✅ 64 % contre 13 %, p < 0,001 |
| H2 | Les parents sont plus inquiets | Mann-Whitney ; khi-deux | ✅ notes plus sévères (p = 0,011), mais l'écart « inquiet oui/non » n'est pas significatif |
| H3 | L'inquiétude varie avec l'âge | Kruskal-Wallis, ANOVA | ❌ non démontrée |
| H4 | Les parents acceptent plus de payer plus | Khi-deux, régression logistique | ⚠️ à la limite (p = 0,067) ; seule la sensibilité au prix compte |
| H5 | Les canaux de découverte varient selon l'âge | Khi-deux, V de Cramér | ✅ réseaux sociaux : 44 % des moins de 26 ans, 18 % des 36 ans et plus |

![Freins à l'achat](figures/enquete_freins.png)

**Le profil du parent qui se censure existe aussi parmi les répondants.** Une segmentation K-Means des attitudes (inquiétude, fréquence d'achat, disposition à payer, sensibilité au prix, nostalgie) fait ressortir un groupe d'environ un quart des répondants qui s'inquiète et achète rarement. Les segments se chevauchent (silhouette 0,18, stabilité moyenne) : ce sont des tendances, pas des blocs.

![Segments de répondants](figures/enquete_segments.png)

**Les réponses ouvertes**, en français, anglais, arabe et darija, ont été codées par thèmes avec un dictionnaire multilingue. Spontanément, Bimo évoque ses produits cultes (Tonik, Golden, Merendina) et l'enfance ; seuls 2 % l'associent à un risque santé. Pour faire confiance à une marque, les répondants demandent d'abord de la transparence sur la composition et une recette plus naturelle.

![Leviers de confiance](figures/verbatims_confiance.png)

**Limite** : échantillon de convenance, jeune (58 % de moins de 26 ans, 50 parents). Les pourcentages décrivent les répondants, pas la population marocaine ; les comparaisons entre groupes restent informatives.

Notebooks : [`enquete_analyse.ipynb`](enquete_analyse.ipynb) (tests statistiques, segmentation) et [`verbatims_nlp.ipynb`](verbatims_nlp.ipynb) (réponses ouvertes).

## Social listening sur YouTube : 1 175 commentaires

Pour compléter l'enquête (ce que les gens répondent quand on les interroge) par ce qu'ils disent spontanément, les commentaires publics de 12 vidéos marocaines sur Bimo et ses concurrents ont été collectés avec l'API officielle YouTube Data v3, selon une règle de sélection écrite à l'avance (le youtubeur homonyme « BIMO » et les recettes sont exclus). Les textes, à 69 % en darija et en arabe, sont codés avec le même dictionnaire multilingue que l'enquête.

![Thèmes YouTube](figures/youtube_themes.png)

**Ce que YouTube ajoute à l'enquête** : la nostalgie et le goût confirment le capital affectif de la marque. Mais un risque n'apparaissait pas dans l'enquête : **23 % des commentaires sur la marque, et la moitié des likes, parlent de boycott** (Bimo appartient à Mondelēz) et de soutien aux marques marocaines (Excelo, Tobigo). La santé, qui domine l'enquête, ne pèse que 7 % en ligne. Pour Bimo Hero, la transparence sur la composition doit donc s'accompagner d'une réponse à la question « qui fabrique, et où ? ».

Un protocole de double codage (60 commentaires, kappa de Cohen) est prêt pour valider le codage. Notebook : [`social_listening_youtube.ipynb`](social_listening_youtube.ipynb).

## Le produit : Bimo Hero

L'enquête montre que le frein n'est pas le prix mais la confiance, et que la confiance se gagne en montrant ce que contient le biscuit.

D'où le produit proposé : **Bimo Hero**, des cookies à l'avoine complète, avec 30 % de sucre raffiné en moins, sans conservateurs, dans un paquet à fenêtre transparente qui montre le biscuit. Quatre saveurs (Choco Oat, Coconut, Cranberry Oat, Vanilla), une couleur par saveur ; prix proposé ci-dessous.

![Gamme Bimo Hero](figures/bimo_hero_gamme.jpg)

## Le prix : une fourchette argumentée

L'enquête dit qu'un supplément est accepté « si la différence est raisonnable » (91 %), mais seuls 32 % paieraient plus sans hésiter, et la sensibilité au prix est le seul facteur qui freine significativement cette disposition. Le prix doit donc rester proche du marché de masse.

Sans nouvelle enquête, la fourchette s'appuie sur un relevé des prix en ligne au Maroc, ramenés au prix pour 100 g ([`data/benchmark_prix.csv`](data/benchmark_prix.csv), sources incluses) :

![Benchmark prix](figures/prix_benchmark.png)

**Proposition : 8 à 10 MAD pour 100 g**, environ deux fois un biscuit Bimo standard, sous la plupart des biscuits sains importés. Deux formats : un sachet goûter de 40 g à 3,50–4 MAD pour l'épicerie et le cartable, une boîte familiale de 200 g à 18–20 MAD pour les supermarchés.

**Limites** : prix de sites en ligne (souvent au-dessus des prix en rayon, plusieurs produits en rupture), coût de fabrication inconnu. C'est une fourchette à valider par un test de prix (Van Westendorp ou Gabor-Granger), pas un prix définitif.

## Le plan média : 2 M MAD pour la rentrée

Le plan suit les étapes de la simulation Digital MediaPRO (StratX) : objectifs, canaux, mix et budget, calendrier, prévision, mesure ([`plan_media.ipynb`](plan_media.ipynb)). Chaque choix s'appuie sur l'enquête, le social listening et des audiences publiées (DataReportal 2026, Marocmétrie) ; les chiffres non mesurés sont marqués comme hypothèses.

**Objectif** : faire essayer Bimo Hero aux parents de 25 à 45 ans pendant la rentrée, avec au moins 60 % de la cible touchée au moins 3 fois en 6 semaines.

**Ce qui change par rapport au plan initial** : 70 % des répondants découvrent les produits en magasin (88 % des 36 ans et plus), alors que les réseaux sociaux ne sont un canal de découverte que pour 18 % des 36 ans et plus. Le budget va donc d'abord au point de vente et à la télévision, qui touche toutes les générations.

![Mix média](figures/media_mix.png)

![Calendrier](figures/media_calendrier.png)

**Prévision** : avec un coût de 25 MAD pour mille impressions, le digital touche environ 60 % des parents visés 4 fois ; dans le scénario prudent, 39 %. Le magasin et la télévision comblent l'écart.

**Point mort** : avec une marge de 0,75 MAD par sachet (hypothèse), il faut 2,7 millions de sachets, soit 27 par épicerie de quartier.

**Mesure** : 100 000 MAD financent un pilote en Casablanca-Settat, comparé aux autres régions, pour mesurer les ventes réellement dues à la campagne (différence de différences, avec le [Campaign Decision Copilot](https://github.com/sara-oulcaid/campaign-decision-copilot)).

**Limites** : pas d'audiences certifiées par cible, coûts unitaires repris du plan initial et à confirmer par devis.

### Le simulateur

[`simulateur/index.html`](simulateur/index.html) est un outil interactif sur le modèle de MediaPRO, appliqué à Bimo Hero : on répartit le budget entre les canaux et il recalcule la couverture et la fréquence chez les parents et les jeunes, la part de chaque cible qui découvre le produit (pondérée par les lieux de découverte mesurés dans l'enquête), les ventes d'essai face au point mort, et propose une répartition optimisée. Toutes les hypothèses sont modifiables et étiquetées (mesuré, source, hypothèse). Il s'ouvre dans un navigateur, sans installation.

![Simulateur média](figures/simulateur_media.png)

## Tableau de bord Power BI

Le modèle [`powerbi/Bimo_dashboard.pbit`](powerbi/Bimo_dashboard.pbit) s'ouvre dans Power BI Desktop et charge les données depuis ce dépôt (choisir « Anonyme » à la connexion). Six pages aux couleurs de la charte Bimo, reliées par des filtres communs (âge, enfants, segment).

| Base clients | Enquête |
| --- | --- |
| ![Base clients](figures/pbi_1_base_clients.png) | ![Enquête](figures/pbi_2_enquete.png) |
| **Canaux par âge** | **Segments** |
| ![Canaux par âge](figures/pbi_3_canaux_age.png) | ![Segments](figures/pbi_4_segments.png) |
| **Voix des clients** | **Prix** |
| ![Voix des clients](figures/pbi_5_voix_clients.png) | ![Prix](figures/pbi_6_prix.png) |

## Lancer le notebook

```bash
pip install -r requirements.txt
jupyter notebook bimo_segmentation.ipynb
```

**Outils** : Python (pandas, scikit-learn, SciPy, statsmodels, matplotlib), API YouTube Data v3, Google Forms, Power BI.
