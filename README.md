# Earth Observation Lab — Télédétection et intelligence artificielle

**Cours et travaux pratiques — Master 2**  
Herearii Metuarea

## Accéder au laboratoire

➡️ **[Ouvrir le site interactif Earth Observation Lab](https://hereariim.github.io/Earth-Observation-Lab/)**

Ce laboratoire propose d'exploiter les images satellitaires Sentinel-2 pour étudier l'évolution de la végétation et de l'urbanisation d'une région. Il prolonge le cours [AI Learning Lab](https://hereariim.github.io/AI-Learning-Lab/) par une application concrète de la vision par ordinateur.

## Objectifs pédagogiques

- Comprendre les bandes spectrales de Sentinel-2 et calculer le NDVI.
- Construire et interpréter une série temporelle de végétation.
- Entraîner un réseau U-Net pour segmenter les zones bâties.
- Évaluer la segmentation à l'aide de l'IoU et du Dice Score.
- Déployer un modèle compatible ONNX dans une application web.
- Quantifier et visualiser les changements d'occupation du sol.

## Programme des travaux pratiques

| Étape | Activité | Résultat attendu |
| --- | --- | --- |
| 1 | Sélectionner une région et une période d'étude | Emprise géographique |
| 2 | Calculer le NDVI à partir de Sentinel-2 | Série temporelle et cartes de végétation |
| 3 | Préparer les images et masques annotés | Jeux train, validation et test |
| 4 | Entraîner et évaluer un U-Net | Modèle de segmentation et métriques |
| 5 | Exporter le modèle au format ONNX et l'importer dans le site | Segmentation des zones bâties |
| 6 | Comparer les acquisitions à différentes dates | Estimation des surfaces bâties et carte des changements |

## TP 1 — Analyse temporelle de la végétation

[Ouvrir le notebook NDVI dans Google Colab](https://colab.research.google.com/github/hereariim/Earth-Observation-Lab/blob/main/ndvi.ipynb)

Le NDVI est calculé à partir du proche infrarouge (B08) et du rouge (B04) :

**NDVI = (NIR − Rouge) / (NIR + Rouge)**

Sélectionnez une région, calculez le NDVI, filtrez les observations insuffisamment couvertes et interprétez les variations saisonnières. Comparez des périodes équivalentes entre années. Le NDVI seul ne permet pas d'identifier avec certitude la cause d'une variation.

Le notebook nécessite un compte Google Earth Engine et un projet Cloud configuré.

## TP 2 — Segmentation et analyse de l'urbanisation

[Ouvrir le notebook U-Net dans Google Colab](https://colab.research.google.com/github/hereariim/Earth-Observation-Lab/blob/main/unet.ipynb)

1. Préparez des patches RGB de 128 × 128 pixels et leurs masques binaires (bâti / non bâti).
2. Séparez géographiquement les données d'apprentissage, de validation et de test avant le découpage.
3. Entraînez le U-Net avec une fonction de coût combinant BCE et Dice Loss.
4. Analysez les courbes de loss, l'IoU et le Dice Score.
5. Exportez le modèle en ONNX, puis importez-le dans le laboratoire web.
6. Analysez l'évolution des zones bâties sur une même emprise.

**Prérequis :** le jeu de données annoté et le modèle entraîné ne sont pas fournis dans le dépôt. Le notebook actuel entraîne et sauvegarde les poids PyTorch ; l'étape d'export ONNX reste à réaliser. Activez un GPU dans Colab si disponible.

Le modèle ONNX doit accepter une entrée float32 [1,3,128,128] en RGB réflectance et produire des logits [1,1,128,128]. Veillez à harmoniser le prétraitement des données d'entraînement et d'inférence.

## Utilisation du site

- Sélectionnez deux coins opposés sur la carte (zone de 2 km de côté maximum).
- Choisissez les dates et le pas temporel : mensuel, trimestriel ou annuel.
- Renseignez un jeton OAuth temporaire Copernicus Data Space. Ne partagez jamais vos identifiants ni votre secret client.
- Lancez l'analyse NDVI ou importez votre modèle ONNX pour analyser l'urbanisation.
- Consultez les courbes, les images RGB, les masques et les cartes de changement ; exportez les résultats en CSV.

Le site dépend de l'accès au Process API Copernicus, de ses quotas et des règles CORS. Les estimations de surface doivent être interprétées en tenant compte de la couverture valide, de la résolution et des erreurs du modèle.

## Ressources

- [Documentation Copernicus Data Space — Process API](https://documentation.dataspace.copernicus.eu/APIs/SentinelHub/Process.html)
- [Google Earth Engine](https://earthengine.google.com/)
- [AI Learning Lab — Deep Learning et vision par ordinateur](https://hereariim.github.io/AI-Learning-Lab/)

**Commencer le TP : https://hereariim.github.io/Earth-Observation-Lab/**
