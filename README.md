<p align="center"><img src="logo.svg" alt="EddyFlix" width="420"></p>

<p align="center"><strong>La médiathèque familiale de votre Freebox</strong><br>
Vos films, séries, musique et photos Jellyfin sur le Player Devialet et le Player Révolution, présentés comme sur une plateforme de streaming.</p>

<p align="center">
<a href="https://eddyflix.leddy.info">Site et guide d'installation</a> ·
<a href="https://eddyflix.leddy.info/compatibilite.html">Formats compatibles</a> ·
<a href="https://eddyflix.leddy.info/tutoriels.html">Tutoriels</a> ·
<a href="https://eddyflix.leddy.info/faq.html">FAQ</a> ·
<a href="https://eddyflix.leddy.info/comparatif.html">EddyFlix et Jellyfin</a> ·
<a href="https://eddyflix.leddy.info/presse.html">Revue de presse</a> ·
<a href="../../issues/new/choose">Signaler un bug ou proposer une idée</a>
</p>

<p align="center"><img src="docs/accueil.jpg" alt="Accueil d'EddyFlix" width="800"></p>

## Nouveau dans la version 2.4 : les jeux en famille et la maison sur la télé

Des fonctions qu'aucune application Jellyfin ne propose :

- **Blind test familial** : votre musique, 15 secondes d'extrait, 4 propositions. On devine le **titre**, l'**artiste**, les deux, ou l'**année**.
  En solo, à plusieurs en se passant la télécommande, ou **en équipes** (rouges contre bleus). **Note sur 100** et **top 10 des records**.
- **Ciné-quiz** (onglet Films) : l'image d'un de vos films, d'abord en **gros pixels**, se précise seconde après seconde. Ou bien sa **musique**.
- **La sonnette sur la télé** : avec **Home Assistant** (Ring, Nest, Aqara…), la caméra de l'entrée s'affiche dans un coin de l'écran
  quand on sonne, **sans couper le film**. Configuration par QR code, la clé d'accès est chiffrée sur le téléphone.
- **Karaoké** : les paroles se colorent au fil du chant (mot à mot si le fichier le permet), quatre façons de les lire avec **P+ / P-**,
  et la **romanisation** des chansons japonaises, chinoises ou coréennes (plugin Fancy Lyrics).
- **Mix du jour** et **radios de vos artistes**, un **diaporama de toutes vos photos**, des **sous-titres à télécharger** depuis le canapé,
  et un **thème de Noël** tout le mois de décembre.

<p align="center">
<img src="docs/blind-test.jpg" alt="Blind test : joueurs, réglages et records" width="400">
<img src="docs/cine-quiz.jpg" alt="Ciné-quiz : l'image du film pixelisée et quatre titres" width="400">
</p>
<p align="center">
<img src="docs/sonnette.jpg" alt="La sonnette sur la télé pendant un film" width="400">
<img src="docs/karaoke.jpg" alt="Karaoké avec romanisation" width="400">
</p>

Tout le détail : [l'historique des versions](CHANGELOG.md). Tutoriels : [la sonnette sur la télé](https://eddyflix.leddy.info/sonnette.html),
[paroles en karaoké et romanisation](https://eddyflix.leddy.info/paroles.html).

## Version 2.3 : la musique et les photos

- **Onglet Musique** : « À la une » (écoutés récemment, titres favoris, playlists, genres), albums, artistes en cercle et clips musicaux.
- **25 genres illustrés** (dont la K-pop), fournis avec l'application.
- **Lecture en cours** : pochette en grand, **paroles synchronisées** (ou en plein écran façon karaoké), spectre animé, minuterie avec fondu,
  boutons à l'écran et **ligne du temps** pour avancer ou reculer.
- **Touches de la télécommande** partout : ▶‖ lecture / pause, << >> titre précédent / suivant, P- aléatoire, P+ répéter, Muet.
- **Mix instantané** sans fin, **titres favoris**, **playlists Jellyfin**, **volume égalisé** d'un album à l'autre, musique dans la recherche.
- **Mini-lecteur** en haut à droite, sous l'heure, sur les autres écrans.
- **Onglet Photos** : dossiers, vue **par mois**, **photos favorites**, souvenirs **« Il y a 1 an, 3 ans… »**, **photo du jour** sur l'accueil,
  **diaporama en musique** (vitesse, ordre, zoom lent), infos de la photo (touche 0), vidéos de famille.
- **Écran de veille** : affiches des films, toutes vos photos ou un album au choix.
- **EddyFlix Replay** : une page « votre année en musique ».

<p align="center">
<img src="docs/musique.jpg" alt="Lecture en cours avec paroles synchronisées et boutons à l'écran" width="400">
<img src="docs/photos.jpg" alt="Onglet Photos avec les souvenirs du jour" width="400">
</p>
<p align="center"><img src="docs/genres.jpg" alt="Les genres musicaux illustrés" width="800"></p>

Ce qu'EddyFlix ajoute à l'application Jellyfin : [le comparatif](https://eddyflix.leddy.info/comparatif.html).

Pour préparer vos fichiers : [Préparer sa musique et ses photos](https://eddyflix.leddy.info/musique-photos.html).

## Nouveautés de la version 2.2

- **Écran de veille Freebox** : choisissez EddyFlix dans les réglages d'écran de veille du Player, pour un diaporama de vos films et séries.
- **Mot de passe avec des lettres** (touche Menu dans la fenêtre du code), **mode simplifié** pour les enfants.
- **« Ce soir on regarde ? »**, **historique**, pastille **Nouveau**, **chapitres** dans la fiche, **notes personnelles**, **EddyFlix Replay**.
- **Sous-titres réglables**, suite des **sagas**, recherche par **année**, heure de fin, **mise en veille** programmée, informations techniques (touche 0).

Détail complet dans le [journal des versions](CHANGELOG.md). Vous voulez la tester ? [Rejoindre la bêta](https://eddyflix.leddy.info/beta.html).

<p align="center">
<img src="docs/ce-soir.jpg" alt="Ce soir on regarde ?" width="400">
<img src="docs/ecran-veille.jpg" alt="Écran de veille" width="400">
</p>

## Pensé pour toute la famille

- **Un profil pour chacun** : avatar, couleur, code PIN ou mot de passe facultatif. Chacun retrouve ses reprises, sa liste, ses films vus, sa langue et ses sous-titres.
- **Contrôle parental** : l'âge maximum fixé dans Jellyfin s'applique, les titres au-delà n'apparaissent pas sur le profil.
- **Le dé** : plus de « on regarde quoi ? ». Un film jamais vu tiré au sort selon le temps disponible, en écartant les genres de votre choix.
- **Des suggestions par profil** : « Parce que vous avez regardé… », « Avec [acteur] », « Réalisé par… ».
- **Bandes-annonces** et **musiques de générique** des séries.
- **Compatibilité vérifiée** : EddyFlix reconnaît votre Player et signale, sur la fiche, un format qu'il ne sait pas lire.

<p align="center">
<img src="docs/profils.jpg" alt="Choix du profil" width="400">
<img src="docs/hasard.jpg" alt="Le dé : un film tiré au sort" width="400">
</p>

## Comme au cinéma

- Fiches complètes : résumé, note, distribution et filmographies, « Ma liste », vu / non vu.
- Séries : navigation par saison, passer l'intro, enchaînement automatique des épisodes.
- Langues audio et sous-titres mémorisés par profil.
- Chapitres du film avec vignettes (touche Bas pendant la lecture) et « Dans le même esprit » sur chaque fiche *(version 2.1)*.
- Lecture directe des fichiers, sans réencodage quand le Player sait les lire.

<p align="center"><img src="docs/fiche.jpg" alt="Fiche d'un film" width="800"></p>

## Ce qu'il faut

- Un **Player Devialet** (Freebox Delta) ou un **Player Révolution**.
- Un serveur **[Jellyfin](https://jellyfin.org) 10.9 ou plus récent** sur votre réseau : NAS, PC, Mac, Docker, Raspberry Pi ou machine virtuelle du Freebox Server (Delta). EddyFlix le détecte automatiquement.
- EddyFlix sur le **FreeStore** : 1,90 € à vie, sans abonnement, mises à jour comprises.

Pas encore de serveur ? Le premier écran propose de découvrir EddyFlix avec le serveur de démonstration de Jellyfin, et un QR code mène au [guide d'installation](https://eddyflix.leddy.info/installation.html).

## Formats et conversion par le serveur

EddyFlix lit vos fichiers tels quels avec le lecteur vidéo du Player, et ne fait appel à Jellyfin pour une conversion que si le Player ne sait pas lire le format *(version 2.1)* :

| Cas | Ce que fait EddyFlix | Serveur nécessaire |
|---|---|---|
| Son **Dolby TrueHD** (copies de Blu-ray) | le son est converti en AC3 5.1, l'image est copiée sans perte | n'importe lequel, même la VM d'une Freebox Delta |
| Image **HEVC, 4K, HDR, Dolby Vision, AV1** sur le **Player Révolution** | l'image est convertie en H.264 1080p pendant la lecture | **puissant** : PC ou mini-PC Intel récent (N100 ou mieux) avec l'accélération matérielle (Intel QuickSync) activée dans Jellyfin |

Réglages par profil :
- **Son TrueHD** : « Converti par le serveur » (par défaut) ou « Lu tel quel » si vous avez un ampli TrueHD.
- **Conversion de l'image** : « Automatique » (par défaut : **activée sur le Player Révolution, désactivée sur le Player Devialet**, qui lit presque tout), « Activée » ou « Désactivée ».
- **Films incompatibles** : « Lecture possible » (par défaut) ou « Lecture bloquée » : un film que ce Player ne sait pas lire ne se lance pas, pratique pour les enfants.

Ces réglages sont rangés dans **Réglages > Compatibilité** (les réglages sont classés par catégories : Profil, Langues, Lecture, Compatibilité, Serveur).

> ⚠️ **Conversion de l'image : il faut un serveur puissant.** Un Raspberry Pi, la plupart des petits NAS et la machine virtuelle d'une Freebox n'y arrivent pas : la lecture saccade ou échoue. Dans ce cas, désactivez la conversion et privilégiez des fichiers en **H.264 1080p**, que le Player Révolution lit directement.

La fiche de chaque film indique le format et ce qu'en fera votre Player (vert : lu directement, orange : converti par le serveur ou lisible avec réserve, rouge : non lisible) ; les films non lisibles portent aussi un pictogramme rouge ⊘ sur leur affiche. Détails sur la page [Compatibilité et formats](https://eddyflix.leddy.info/compatibilite.html).

> **EddyFlix ne contient aucun film ni aucune série** et ne donne accès à aucun catalogue : l'application affiche uniquement les vidéos que vous possédez déjà sur votre serveur Jellyfin.

## Tutoriels pas à pas

Installer Jellyfin : [Windows 11](https://eddyflix.leddy.info/jellyfin-windows.html) · [Mac](https://eddyflix.leddy.info/jellyfin-macos.html) · [Raspberry Pi](https://eddyflix.leddy.info/jellyfin-raspberry-pi.html) · [Synology](https://eddyflix.leddy.info/jellyfin-synology.html) · [QNAP](https://eddyflix.leddy.info/jellyfin-qnap.html) · [Docker et Portainer](https://eddyflix.leddy.info/jellyfin-docker.html) · [machine virtuelle de la Freebox Delta](https://eddyflix.leddy.info/installation.html#freebox)

- [Bien nommer et ranger ses films et séries](https://eddyflix.leddy.info/ranger.html)
- [Préparer sa musique et ses photos](https://eddyflix.leddy.info/musique-photos.html) : albums, paroles, volume égalisé, photos de famille
- [Avoir des sous-titres en français](https://eddyflix.leddy.info/soustitres.html)
- [Préparer EddyFlix pour la famille](https://eddyflix.leddy.info/famille.html) : profils, codes PIN, contrôle parental
- [Convertir une vidéo avec HandBrake](https://eddyflix.leddy.info/convertir.html) : pour le Player Révolution
- [Bandes-annonces et musiques de générique](https://eddyflix.leddy.info/bandes-annonces.html)
- [« Passer l'intro » avec Intro Skipper](https://eddyflix.leddy.info/intro-skipper.html)
- [Un serveur Intel pour le Player Révolution](https://eddyflix.leddy.info/serveur-intel.html) : conversion de l'image avec Intel Quick Sync

## Ils en parlent

- **Univers Freebox**, 15 décembre 2026 : [L'application d'un abonné pour créer son propre Netflix confirme sa compatibilité avec le Player Révolution et fait le plein de nouveautés](https://www.universfreebox.com/article/602841/freebox-lapplication-dun-abonne-pour-creer-son-propre-netflix-confirme-sa-compatibilite-avec-le-player-revolution-et-fait-le-plein-de-nouveautes)
- **News-Eco** (communiqué de Bisatel Telecom), 7 décembre 2026 : [Player Devialet : un Netflix personnel pour 1,90 €, sans abonnement](https://www.news-eco.com/communique/player-devialet-un-netflix-personnel-pour-190-e-sans-abonnement/)
- **Univers Freebox**, 5 décembre 2026 : [Un abonné Freebox lance une nouvelle application sur le FreeStore pour créer son propre Netflix](https://www.universfreebox.com/article/602238/un-abonne-freebox-lance-une-nouvelle-application-sur-le-free-store-pour-creer-son-propre-netflix)

## Rejoindre la bêta ou écrire en privé

Les nouveautés passent d'abord par une version bêta. Pour y participer, ou pour une question privée : [formulaire de contact](https://eddyflix.leddy.info/beta.html) (réponse par e-mail).

## Signaler un bug ou proposer une idée

Onglet **[Issues](../../issues)** > **New issue**, puis « Signaler un bug » ou « Proposer une idée ».

> Les tickets sont publics : n'y mettez jamais de mot de passe, de clé API, de code PIN ni d'identifiant de votre Freebox.

---

Projet personnel, indépendant de Free, Devialet et Jellyfin. Les affiches visibles sur les captures sont celles de films fictifs.
