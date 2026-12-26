# Cible sonore

Entraînement au tir au pointeur laser guidé par le son, pour les tireurs non-voyants ou malvoyants.

Un smartphone filme la cible, détecte le point laser, et indique sa position par des sons (tonalité selon la distance au centre, ou hauteur et rythme selon les axes). Une voix annonce le score de chaque tir et récapitule la série. Un mode souris / trackpad permet de tester sans matériel.

Site : https://mirebeau.github.io/cible-sonore/

Conçu pour les cibles cartonnées de 15 cm à 6 anneaux (disque crème sur fond rouge). Sur iPhone, « Sur l'écran d'accueil » l'installe comme une application.

Tout tient dans `index.html` (HTML, CSS et JavaScript, sans dépendance). La caméra nécessite HTTPS, ou `localhost`.

Version imprimable : [télécharger le mode d'emploi (PDF)](https://github.com/Mirebeau/cible-sonore/raw/main/mode-emploi.pdf).

## Mode d'emploi

### 1. Préparer le téléphone (une fois)

- Ouvrir le site dans Safari, puis Partager › **Sur l'écran d'accueil** : il s'ouvre ensuite comme une application.
- Autoriser la caméra **pour ce site seulement**, pour ne pas avoir à redonner la permission à chaque fois : dans Safari, sur la page du site, bouton « aA » à gauche de la barre d'adresse › **Réglages du site web** › Caméra › **Autoriser**. Vérifier ensuite en lançant le site depuis l'écran d'accueil ; s'il redemande la caméra, répondre « Autoriser ». (Éviter Réglages › Safari › Caméra › Autoriser : ce réglage vaut pour tous les sites.)
- Désactiver le **mode silencieux** : sinon les bips sont muets (la voix, elle, passe).
- Pour une longue séance : téléphone **branché**, luminosité au minimum (l'écran n'est pas utile au tireur).

### 2. Installer la cible et le téléphone (avec une personne voyante)

- Fixer la cible au mur et poser le téléphone sur un support stable (pied, perche), à côté du tireur ou face à la cible. Le téléphone ne doit plus bouger ensuite.
- La cible doit être entière dans l'image, avec un peu de mur autour. Pendant la calibration, Zoom + / − agrandit l'image affichée pour toucher plus facilement une cible lointaine.
- Pièce **éclairée** pour la calibration (le tir, lui, fonctionne aussi dans le noir).

### 3. Calibrer

- Appuyer sur **Calibration**, puis toucher la cible sur l'image. Après un compte à rebours de 3 secondes (ne plus toucher le téléphone), la cible est repérée automatiquement : « Calibration réussie ».
- En cas d'échec, l'image s'agrandit autour du point touché : toucher à nouveau le centre de la cible, ou utiliser la **calibration manuelle** (toucher les 4 points où la croix coupe le cercle extérieur : haut, droite, bas, gauche).
- La calibration est mémorisée. Elle est vérifiée automatiquement ; si la cible ou le téléphone a bougé, un message demande de recalibrer.

### 4. Tirer

- **Toucher l'écran une fois** (n'importe où) pour activer le son : Safari l'exige avant de jouer des sons ou de faire parler la voix.
- Allumer le laser et le diriger vers la cible en se guidant à l'oreille :
  - **sur la cible** : une tonalité, de plus en plus aiguë en s'approchant du centre (mode « Tonalité »), ou des bips dont la hauteur et le rythme indiquent la position (mode « Hauteur + rythme ») ; un accord au centre ;
  - **hors de la cible** (jusqu'à environ une cible et demie du centre) : un tic grave et, toutes les 3 secondes, la direction (« Hors cible, en haut ») ;
  - option **Axes** : une note douce quand le point traverse un axe (plus aiguë pour l'axe vertical, plus grave pour l'axe horizontal).
- **Tirer** selon le mode choisi :
  - **Tir : éteindre** : viser au moins 0,3 s, puis éteindre le laser. Le tir est validé au bout d'une seconde ;
  - **Secousse** : donner un petit coup vers le haut, puis éteindre le laser ou sortir de la cible.
- Un « toc » marque le tir, puis la voix annonce le score et la direction (« 4, à 2 heures »). Le meilleur point des dernières 0,3 s avant le tir est retenu.
- **Nouvelle série** remet le compteur à zéro. Les directions peuvent être dites en heures (« 5 heures ») ou en mots (« bas-droite »).

### 5. Avec VoiceOver

Le bouton en bas de l'accueil (« Activer le son » avant le premier toucher) devient alors **Couper la voix des boutons** : il supprime les confirmations vocales des boutons (déjà lues par VoiceOver). Le guidage sonore et l'annonce des scores restent toujours actifs.

### 6. Réglages avancés et dépannage

- **Réglages avancés** : volume, vitesse de la voix, taille de la cible, durée de la fenêtre du meilleur point, amplitude de la secousse, sensibilité de la caméra… En haut : **Revenir aux réglages par défaut**, et **Mode souris** / **Mode caméra** (le mode souris permet d'essayer sans caméra ni laser, au trackpad ou à la souris).
- Caméra refusée par erreur : le site passe en mode souris et le bouton **Activer la caméra** apparaît à la place de Calibration. S'il ne redemande rien : dans Safari, « aA » › Réglages du site web › Caméra › « Autoriser », puis relancer le site. En dernier recours seulement : Réglages › Safari › Caméra (réglage valable pour tous les sites).
- Le point n'est pas détecté : vérifier l'éclairage, le zoom, la stabilité du téléphone, et recalibrer.
- Pour signaler un problème : **Enregistrer une vidéo** (en haut des Réglages avancés) revient à l'accueil, attend 5 secondes, puis filme la cible. ⏹ arrête l'enregistrement, ⬇ télécharge la vidéo (le journal des détections y est inclus). L'enregistrer dans « Fichiers » plutôt que dans Photos, et l'envoyer.

**Sécurité laser** : ne jamais viser les yeux, une personne ou un animal ; personne entre le tireur et la cible ; pointeur de classe 1 ou 2 uniquement.

Réalisé par Claude (IA d'Anthropic) sous la supervision de J.M. Mirebeau.
