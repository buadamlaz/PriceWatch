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
  <a href="https://chromewebstore.google.com/detail/pricewatch/neabiodpgpebbbjllfcecgjhenglaemb"><img src="../../assets/badges/chrome-web-store-fr.png" width="238" alt="Disponible sur le Chrome Web Store"></a>
</p>

## Qu'est-ce que PriceWatch ?

PriceWatch est une extension Chrome qui surveille les prix des produits pour vous. Faites un clic
droit sur un prix dans n'importe quelle boutique, indiquez combien vous êtes prêt à payer, et
PriceWatch vérifie la page en arrière-plan. Dès que le prix descend jusqu'à votre objectif, vous
êtes prévenu immédiatement.

Elle fonctionne sur n'importe quel site, pas seulement sur une liste fixe de boutiques prises en
charge : vous désignez le prix, PriceWatch retient où il se trouve.

## Points forts

- 🎯 **Fonctionne sur toutes les boutiques en ligne.** Clic droit sur un prix, sélectionnez-le, c'est tout. Les prix découpés (comme `100` et `,84` séparés) sont reconnus automatiquement.
- 📋 **Une liste qui montre ce qui a changé.** Cartes de synthèse (suivis, en baisse sur 24 h, à surveiller), filtres, tri et un mini graphique des prix sur chaque ligne.
- 🧺 **Plusieurs à la fois.** Sélectionnez des produits pour les mettre en pause, les vérifier, les déplacer ou les supprimer ensemble, ou glissez un produit sur une catégorie.
- 📈 **Une page par produit.** Prix actuel, le plus bas et le plus haut, un graphique sur 7 jours, 30 jours ou tout, et un conseil d'achat.
- 💰 **Un objectif en un clic.** Le prix lu sur la page s'affiche en grand ; un clic place l'alerte 5, 10, 15 ou 20 % en dessous.
- ⏱️ **Votre rythme.** Toutes les 15 minutes, toutes les quelques heures, une fois par jour ou à votre intervalle, par produit. Modes rapide et page complète, choisis pour vous.
- 🔔 **Des notifications à votre goût.** Compteur rouge sur l'icône, notification du navigateur, son (12 au choix), votre bot Telegram, Gotify ou un webhook (Discord, Slack et autres).
- 💾 **Sauvegarde et restauration.** Tous les suivis, l'historique, les catégories et les paramètres dans un fichier JSON. Au chargement, remplacez ou fusionnez.
- 🔒 **Confidentiel par conception.** Pas de compte, pas d'analyse, pas de serveur à nous. Votre liste reste dans votre navigateur.
- 🌓 **Clair, sombre ou automatique.** 🌍 **6 langues :** English, Türkçe, Deutsch, Español, Français, Русский.

## Comment ça marche

1. Ouvrez une page produit et faites un clic droit sur le prix → **Suivre ce prix**.
2. Cliquez sur l'élément du prix pour le confirmer.
3. Fixez un prix cible et la fréquence de vérification. Enregistrez.
4. PriceWatch vérifie la page selon le rythme choisi et vous alerte quand le prix atteint votre
   objectif.

La première fois que vous suivez un produit sur un nouveau site, Chrome vous demande d'autoriser
PriceWatch à lire ce site. PriceWatch ne demande jamais l'accès à tous les sites à la fois.

## Captures d'écran

**Liste de suivi** : prix, dernière variation et mini graphique de chaque produit ; filtrez, triez, sélectionnez-en plusieurs.

<table>
  <tr>
    <th width="50%">Clair</th>
    <th width="50%">Sombre</th>
  </tr>
  <tr>
    <td><img src="../../assets/screenshots/fr/1-trackers.png" alt="Liste de suivi (Clair)"></td>
    <td><img src="../../assets/screenshots/fr/1-trackers-dark.png" alt="Liste de suivi (Sombre)"></td>
  </tr>
</table>

**Page produit** : graphique des prix, prix le plus bas et le plus haut, réglages et conseil d'achat.

<table>
  <tr>
    <th width="50%">Clair</th>
    <th width="50%">Sombre</th>
  </tr>
  <tr>
    <td><img src="../../assets/screenshots/fr/2-detail.png" alt="Page produit (Clair)"></td>
    <td><img src="../../assets/screenshots/fr/2-detail-dark.png" alt="Page produit (Sombre)"></td>
  </tr>
</table>

**Ajout d'un produit** : prix lu, objectifs rapides, fréquence et notifications sur un seul écran.

<table>
  <tr>
    <th width="50%">Clair</th>
    <th width="50%">Sombre</th>
  </tr>
  <tr>
    <td><img src="../../assets/screenshots/fr/3-add-tracker.png" alt="Ajouter un suivi (Clair)"></td>
    <td><img src="../../assets/screenshots/fr/3-add-tracker-dark.png" alt="Ajouter un suivi (Sombre)"></td>
  </tr>
</table>

**Paramètres** : langue, son, canaux par défaut, sauvegarde et restauration, Telegram, Gotify et webhooks.

<table>
  <tr>
    <th width="50%">Clair</th>
    <th width="50%">Sombre</th>
  </tr>
  <tr>
    <td><img src="../../assets/screenshots/fr/4-settings.png" alt="Paramètres (Clair)"></td>
    <td><img src="../../assets/screenshots/fr/4-settings-dark.png" alt="Paramètres (Sombre)"></td>
  </tr>
</table>

<sub>Les captures utilisent des données d'exemple.</sub>

## Canaux de notification

| Canal | Ce qu'il vous faut |
|---|---|
| Notification du navigateur | Rien |
| Son | Rien (choisissez l'un des 12 sons dans les Paramètres) |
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
