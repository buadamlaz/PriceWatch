<p align="center">
  <img src="../../assets/logo/pricewatch-logo-256.png" width="128" alt="Logo PriceWatch">
</p>

<h1 align="center">PriceWatch</h1>

<p align="center">
  <b>Fixez votre prix. On le surveille pour vous.</b><br>
  Suivez les prix sur toute boutique en ligne. Fixez un prix cible, soyez alerté s'il baisse.<br>
  Pas de compte. Pas de pub. Pas de pistage.
</p>

<p align="center">
  <a href="../../README.md">English</a> · <a href="../tr/README.md">Türkçe</a> · <a href="../de/README.md">Deutsch</a> · <a href="../es/README.md">Español</a> · <b>Français</b> · <a href="../ru/README.md">Русский</a><br>
  <a href="PRIVACY.md">Politique de confidentialité</a>
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/pricewatch/neabiodpgpebbbjllfcecgjhenglaemb"><img src="https://img.shields.io/badge/Ajouter%20%C3%A0%20Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Ajouter à Chrome" height="40"></a>
</p>

## Qu'est-ce que PriceWatch ?

PriceWatch est une extension Chrome qui surveille les prix des produits pour vous. Faites un clic
droit sur un prix dans n'importe quelle boutique, indiquez combien vous êtes prêt à payer, et
PriceWatch vérifie la page en arrière-plan. Dès que le prix descend jusqu'à votre objectif, vous
êtes prévenu immédiatement.

Elle fonctionne sur n'importe quel site, pas seulement sur une liste fixe de boutiques prises en
charge : vous désignez le prix, PriceWatch retient où il se trouve.

## Points forts

- 🎯 **Fonctionne sur toute boutique en ligne.** Clic droit sur le prix, sélection, c'est fait. Les
  prix découpés (comme `100` + `,84` en parties séparées) sont reconnus automatiquement.
- ⚡ **Deux modes d'analyse.** Un mode rapide pour les pages ordinaires et un chargement complet de
  la page pour les boutiques qui affichent le prix avec JavaScript. La détection automatique choisit
  le bon.
- ⏱️ **Votre rythme.** Vérification toutes les quelques minutes ou toutes les quelques heures, par
  produit.
- 🔔 **Des alertes à votre façon.** Un compteur rouge sur l'icône de la barre d'outils pour chaque
  baisse que vous n'avez pas encore vue, plus notification du navigateur, son (9 au choix), votre
  propre bot Telegram, Gotify ou un webhook (Discord, Slack et autres).
- 📈 **Historique des prix.** Un graphique de chaque vérification et la variation en pourcentage
  depuis la précédente.
- 🗂️ **Catégories.** Classez vos produits en catégories et sous-catégories ; recherchez partout.
- 🔒 **Confidentialité par conception.** Pas de compte, pas de statistiques, pas de serveur à nous.
  Votre liste reste dans votre navigateur.
- 🌓 **Clair ou sombre.** Suit votre navigateur par défaut ; changez à tout moment avec
  l'interrupteur soleil/lune.
- 🌍 **6 langues.** English, Türkçe, Deutsch, Español, Français, Русский.

## Comment ça marche

1. Ouvrez une page produit et faites un clic droit sur le prix → **Suivre ce prix**.
2. Cliquez sur l'élément du prix pour le confirmer.
3. Fixez un prix cible et la fréquence de vérification. Enregistrez.
4. PriceWatch vérifie la page selon le rythme choisi et vous alerte quand le prix atteint votre
   objectif.

La première fois que vous suivez un produit sur un nouveau site, Chrome vous demande d'autoriser
PriceWatch à lire ce site. PriceWatch ne demande jamais l'accès à tous les sites à la fois.

## Captures d'écran

**Tous vos suivis en un coup d'œil** : prix actuel, cible, variation et prochaine vérification.

![Liste des suivis](../../assets/screenshots/fr/1-trackers.png)

**L'historique des prix de chaque produit**, ici en mode sombre.

![Détail du produit avec graphique des prix](../../assets/screenshots/fr/2-detail-dark.png)

**Ajouter un produit** : clic droit sur le prix de la page, puis fixez votre objectif. La devise et
le format des nombres sont détectés pour vous.

![Ajouter un suivi de prix](../../assets/screenshots/fr/3-add-tracker.png)

**Paramètres** : langue, son de notification, Telegram, Gotify et webhooks.

![Paramètres](../../assets/screenshots/fr/4-settings-dark.png)

<sub>Les captures utilisent des données d'exemple.</sub>

## Canaux de notification

| Canal | Ce qu'il vous faut |
|---|---|
| Notification du navigateur | Rien |
| Son | Rien (choisissez l'un des 9 sons dans les Paramètres) |
| Compteur de la barre d'outils | Rien. Toujours actif : compte les baisses non vues et se remet à zéro à l'ouverture de PriceWatch |
| Telegram | Votre propre jeton de bot et ID de discussion (via @BotFather) |
| Gotify | L'URL de votre serveur Gotify et un jeton d'application |
| Webhook | Toute URL qui accepte un POST JSON. Les webhooks Discord et Slack fonctionnent tels quels |

## Confidentialité

PriceWatch n'a ni comptes utilisateurs, ni statistiques, ni publicité, ni serveur à lui. Il se
connecte uniquement aux pages produits que vous choisissez de suivre et, si vous les configurez, à
votre propre bot Telegram, serveur Gotify ou webhook. Vos produits, votre historique de prix et vos
réglages ne quittent jamais votre navigateur.

Lisez la [Politique de confidentialité](PRIVACY.md) complète.

## Notes de version

Voir [CHANGELOG.md](../../CHANGELOG.md) (en anglais).

## Contact

Questions, idées ou bugs ? Merci d'ouvrir une issue dans ce dépôt.
