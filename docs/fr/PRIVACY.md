# Politique de confidentialité de PriceWatch

[English](../../PRIVACY.md) · [Türkçe](../tr/PRIVACY.md) · [Deutsch](../de/PRIVACY.md) · [Español](../es/PRIVACY.md) · **Français** · [Русский](../ru/PRIVACY.md)

_Dernière mise à jour : 5 décembre 2026_

PriceWatch est une extension Chrome qui suit les prix des produits sur les pages web que vous
choisissez. Cette politique explique quelles données l'extension traite et où elles vont.

_La [version anglaise](../../PRIVACY.md) fait foi ; cette traduction est fournie à titre informatif._

## En bref

- Pas de compte, pas de connexion.
- Pas de statistiques, pas de rapports de plantage, pas de publicité, pas de pistage.
- PriceWatch n'a pas de serveur à lui. Nous ne recevons jamais vos données.
- Tout ce que vous enregistrez reste dans le stockage local des extensions de votre navigateur.

## Données stockées sur votre appareil

PriceWatch stocke les éléments suivants uniquement dans le stockage local des extensions de Chrome
(`chrome.storage`) sur votre ordinateur :

- Les produits que vous suivez : adresse de la page (URL), le nom que vous lui avez donné, la
  position du prix sur la page (un sélecteur CSS), votre prix cible, la fréquence de vérification et
  vos choix de notification.
- L'historique des prix de chaque produit (jusqu'aux 200 dernières vérifications).
- Vos catégories et réglages (langue, son, délai d'attente par défaut).
- Si vous les configurez : le jeton de votre bot Telegram et votre ID de discussion, l'adresse et le
  jeton de votre serveur Gotify, et l'adresse de votre webhook.
- Un identifiant aléatoire créé à l'installation. Il ne quitte jamais votre appareil et n'est pas
  utilisé aujourd'hui.
- Pour le dépannage, une copie du contenu de la page lors de la dernière vérification de chaque
  produit. Cette copie est temporaire et supprimée à la fermeture du navigateur.

Ces données ne sont pas synchronisées avec votre compte Google et ne nous sont pas envoyées. La
désinstallation de l'extension les supprime.

## Connexions réseau

PriceWatch se connecte à Internet uniquement dans ces buts :

1. **Les pages produits que vous suivez.** Pour lire le prix actuel, PriceWatch charge chaque page
   suivie selon le rythme que vous avez fixé. En mode rapide, la page est téléchargée sans vos
   cookies. En mode page complète, la page est ouverte dans une fenêtre de navigateur réduite,
   exactement comme si vous l'aviez visitée : la boutique voit donc une visite normale depuis votre
   navigateur, cookies compris.
2. **Les services de notification que vous configurez vous-même.** Quand un prix atteint votre
   objectif et que vous les avez activés, PriceWatch envoie un court message (nom du produit, prix et
   adresse de la page) directement depuis votre navigateur à :
   - Telegram (`api.telegram.org`), via votre propre bot,
   - votre propre serveur Gotify,
   - l'adresse de webhook que vous avez saisie (par exemple Discord ou Slack).

   Ces services sont exploités par des tiers selon leurs propres politiques de confidentialité.

PriceWatch n'envoie rien ailleurs.

## Autorisations

- **L'accès à un site** est demandé un site à la fois, uniquement quand vous commencez à y suivre un
  produit ou configurez un service de notification. Vous pouvez le révoquer à tout moment dans les
  paramètres des extensions de Chrome.
- **Scripting / onglet actif** : pour vous permettre de choisir le prix sur la page affichée et pour
  lire le prix en mode page complète.
- **Stockage, alarmes** : pour enregistrer votre liste et lancer les vérifications à l'heure prévue.
- **Notifications, offscreen** : pour afficher les notifications du navigateur et jouer le son
  d'alerte.
- **Menus contextuels** : pour l'option « Suivre ce prix » du clic droit.
- **Declarative Net Request** : pour retirer l'en-tête `Origin` de l'extension des requêtes envoyées
  aux services de notification que vous avez configurés, car certains serveurs refusent les requêtes
  qui le contiennent. Il n'est utilisé pour aucun autre trafic.

## Enfants

PriceWatch ne s'adresse pas aux enfants et ne traite pas sciemment de données d'enfants.

## Modifications

Si cette politique change, la nouvelle version sera publiée ici avec une nouvelle date.

## Contact

Merci d'ouvrir une issue dans ce dépôt GitHub.
