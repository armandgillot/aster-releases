# Aster

Lecteur IPTV indépendant pour Android et Fire TV, en sept langues : français, anglais, espagnol, allemand, italien, portugais et arabe.

[Télécharger la dernière version](https://github.com/armandgillot/aster-releases/releases/latest)

[Site officiel Aster](https://aster-player.com)

Version actuelle : **0.9.17** — [Télécharger l’APK](https://github.com/armandgillot/aster-releases/releases/download/v0.9.17/aster-0.9.17.apk).

- Profils : suppression d’un profil et de ses données, avec confirmation.

- Replay : repli automatique sur les autres formats d’archive et les autres sources de la chaîne. Longues séries : épisodes affichés par groupes. Paramètres : page Profils repensée, titre visible sous la télécommande.

- Ouverture : l’accueil s’affiche dès que les données de l’appareil sont lues, sans attendre TMDB ni le comptage du catalogue.

- Actualisation : une source en panne ne bloque plus les autres, et une liste vide du fournisseur n’efface plus le catalogue enregistré.

- Sources : désactiver toutes les sources n’affiche plus l’écran de première installation ; rien n’est effacé.

- Films et Séries : filtres par genre et par pays d’origine, avec effacement en un geste. Fiche technique (réalisation, budget, recettes, studios, pays) sur les fiches.

- Sept langues et choix du pays du catalogue dans Paramètres › Langue et pays : résumés, tendances, plateformes, classifications et chaînes mises en avant suivent ce choix. Interface de droite à gauche en arabe. Rien ne change pour les installations en français.

- Télévision : petits textes agrandis pour une lecture depuis le canapé (guide, chaînes, fiches, badges). Affiches : le titre ne se superpose plus à celui imprimé sur l’image.

- Audio : profils sonores appliqués aux pistes haute résolution et sélection Sonos corrigée pour les formats identifiés pendant le décodage.

- Séries : progression des épisodes sur la ligne disponibilité/date. Recherche, nouveautés et plateformes prioritaires sur les traitements de fond.

- Sonos : routage du volume système Android vers l’enceinte, y compris quand les touches ne passent pas par la fenêtre d’Aster. Décalage initial à 0 ms ; réglages personnalisés conservés.


- Sonos : volume et muet depuis les touches reçues par Aster ou le menu Sonos ; pause/reprise fiabilisée et synchronisation réglable sans reconnexion.


- Sonos (expérimental) : sortie audio vers une enceinte locale, image conservée dans Aster et décalage réglable.
- Préparation de la bibliothèque sur mobile : indicateur animé et chargement en arrière-plan.
- Fiches : barres de chargement retirées.
- Replay : reprise réseau corrigée pour les archives TS sans durée annoncée.

- Actualisation du catalogue beaucoup plus rapide : seuls les titres nouveaux, modifiés ou supprimés sont écrits.

- Correction du refus d’import « Le catalogue est encore occupé » : la vérification de fond des titres de l’accueil ne parcourt plus tout le catalogue.

- Import du catalogue accéléré : lecture en un seul passage et analyse des titres allégée ; lors d’une actualisation, seuls les titres nouveaux ou modifiés sont analysés.

- TV en direct : fiches chaînes entièrement repensées, programme actuel et suivant, accès direct au replay et navigation à la télécommande fiabilisée.
- Lecteur TV : Pause/Reprendre et changement de source rapide ; audio et sous-titres dans Options.
- Guide TV : aperçu du programme sélectionné et ouverture de la fiche depuis le logo ou le nom de la chaîne, sans bouton Détails dans le bandeau.

- Fiches : genres affichés une seule fois sous la note, image de fond fondue sur la gauche sans coupure.
- Télécommande : arrivée sur le premier titre à gauche depuis le haut des pages, retours fiables depuis le menu, les fiches et les Paramètres ; grandes sagas centrées jusqu’à la dernière rangée.
- TV en direct : arrivée sur le programme en cours et même programme dans le lecteur que dans le guide ; noms des chaînes lisibles sur téléphone.

- Nouvelle présentation cinéma des jaquettes, cartes et fiches films/séries ; logos conservés et marges adaptées au téléphone.
- Cartes acteurs et plateformes harmonisées, genres illustrés et navigation TV améliorée dans les recherches et les fiches.

- Animations : focus progressif des cartes, apparition douce des fiches et menu TV adouci.

- Stabilité TV : fermeture lors du changement de listes corrigée ; mémoire de restauration du focus bornée pendant les longues sessions.

- Ajout d’une source sur la TV depuis le navigateur de n’importe quel téléphone, par QR code. Lecture refusée : abonnement expiré, écrans simultanés atteints ou VPN actif clairement signalés.
- Section Stockage et diagnostic de connexion explicite (0.8.78).

- Télécommande : entrée des fiches sur la première action disponible, saison sélectionnée respectée et mémoire des carrousels. Nouveautés sans doublon dans la mise à jour.

- Lecteur : écran d’erreur fiable à la télécommande, choix d’une autre version et « Épisode suivant » corrigés.
- Films marqués vus avant la fin : « Reprendre à… » depuis la fiche. Séries : saison conservée au retour, épisodes sans numéro de saison affichés.
- Réseau : DNS du réseau en dernier recours quand le DNS chiffré est bloqué ; serveurs du réseau local de nouveau joignables.
- Mise à jour : reprise de l’installation après l’autorisation Android, fichier supprimé une fois installé.
- Épisodes indisponibles accessibles à la télécommande (0.8.75).

- Séries : épisodes en cache affichés immédiatement, puis vérification ciblée après 30 minutes sans déplacer la saison ou la sélection. Les épisodes connus restent disponibles si la vérification échoue.

- Licence : vérification auprès du service à chaque démarrage ; sans connexion, l’application reste bloquée jusqu’à la vérification. Activation corrigée sur Android 6.
- Lecteur : avance rapide maintenue plafonnée, reprise du direct après une pause, reconnexion automatique des flux directs interrompus, écran d’erreur navigable à la télécommande.
- Guide TV : heure de Paris partout, téléchargement suspendu pendant un import, guides volumineux pris en charge.
- Identifiants protégés en cas d’erreur temporaire du stockage sécurisé ; favoris et épisodes vus fiabilisés ; saturation réduite en audio « Compatibilité ».

- Paramètres : sections « Mise à jour » et « Licence » séparées pour plus de lisibilité.

- Replay : archives explicitement signalées dans le guide reconnues même sans durée annoncée dans le catalogue ; recherche sur les autres versions de la chaîne si nécessaire.

- Lecteur replay : titre du programme, chaîne, date et horaires de diffusion affichés, y compris après recréation du lecteur.

- Fiches des chaînes : onglets Programme et Replay distincts ; retour à la chaîne consultée dans la grille, y compris après un changement dans le lecteur.
- Bouton Maintenant supprimé ; la touche Retour ramène la grille au direct.

- Guide TV : centrage horizontal corrigé aux deux bords, titres longs visibles et fenêtre de 24 heures selon les programmes disponibles.
- Lecteur : Replay remplace Chaînes et ouvre directement les archives de la chaîne en cours.

- Replay : recherche d’une version fournissant des archives, sans changer la préférence du direct.
- TV : heure consultée conservée pendant le défilement haut/bas et numéros recentrés dans leurs boutons.

- TV : guide local prioritaire, import optimisé, focus centré et retour à la même case après une fiche. Bouton Maintenant et progression du direct.

- Guide TV : programmes conservés sur l’appareil, import global XMLTV en arrière-plan et secours individuel pour les chaînes manquantes. Le premier téléchargement peut prendre du temps.

- Guide TV : focus centré et chargement direct du guide court ; demandes hors écran annulées.

- Guide TV : bandeau compact sans synopsis, logos sans fond ajouté et chargements conservés pendant le défilement.

- Guide TV : grille plus compacte, logos restaurés et recherche EPG sur les autres versions disponibles.

- Nouveau guide TV : programmes par chaîne, lecture directe et accès au replay depuis la fiche.

- Nouveau lecteur : commandes épurées pour les chaînes, films et séries, avec sélection lisible à la télécommande.
- Timeline des films et séries sur toute la largeur ; logos TMDB et logos des chaînes conservés.
- Accès aux épisodes, à l’épisode suivant, au programme TV et au retour au direct depuis le lecteur.

- Replay : accès placé au début du Guide TV ; horaires fiabilisés après redémarrage et lecture sur la version de la chaîne correspondant au guide.

- Catalogue : filtre français respecté pour les films et séries, y compris après reconnaissance TMDb ; versions VOSTFR conservées.
- Favoris : plantage corrigé lors des changements répétés entre « Vu » et « Non vu », notamment à la télécommande.
- Petits écrans : bandeaux de mise à jour et d’actualisation plus lisibles ; boutons adaptés aux grandes polices.
- Lecteur : fond de focus circulaire explicite sur lecture/pause et retour direct à la fiche en cours.

- Paramètres : sources présentées dans des cartes adaptées au mobile et à la TV, actions accessibles et édition des identifiants dans une fenêtre dédiée.
- Audio : décodeur logiciel FFmpeg intégré pour les pistes AC-3/E-AC3 et d’autres formats, même sans décodeur Android compatible. Mode PCM stéréo activé par défaut sur Blackview.
- [Sources et licences du décodeur audio](https://github.com/armandgillot/aster-releases/releases/latest/download/aster-audio-decoder-sources.tar.xz).
- Licence expirée ou refusée : accès bloqué immédiatement, sans délai de régularisation.

- Vérifications automatiques de la licence et des mises à jour à chaque ouverture ou retour dans l’application.
- Moteur de lecture Media3 1.11.1, avec des améliorations de gestion des canaux et des buffers audio.

- Sources Xtream activables ou désactivables individuellement sans supprimer les identifiants ni le catalogue.
- Lecteur : sauts progressifs en maintenant la timeline et accélération des appuis répétés sur ±10 secondes. Logo des chaînes TV en bas à droite.
- Favoris : filtre « Non vu » et suppression des favoris vus avec confirmation.
- Apparition en fondu des images chargées.

- Recherche sur les plateformes : texte indicatif réduit et affiché sur une seule ligne, avec points de suspension si nécessaire.

- Lecteur : déplacements de 5 secondes sur la timeline et cumul des clics rapprochés sur ±10 secondes.
- Analyse des versions plus tolérante aux serveurs lents et aux fichiers sans durée annoncée, avec possibilité de réessayer.
- Favoris : carrousels Films, Séries et Chaînes, filtre « Vu » et suppression par sélection.
- Placeholders acteurs, header de saga fixe et commandes du lecteur simplifiées.

- TV : plantage corrigé lors des changements de filtres, notamment « Séries → Tout » et « Populaires → Nouveautés ».
- Filtres et focus conservés pendant le remplacement des résultats ; retours de fiche et de chaîne vérifiés.

- Plateformes : premiers résultats reconnus affichés plus tôt, notamment sur Crunchyroll avec « Nouveautés ».
- Vérifications des titres traduits en parallèle et chargement du filtre précédent suspendu.
- Pages conservées au retour, ordre du catalogue et reconnaissance multilingue préservés.

- Catalogue multilingue : titres traduits et alternatifs officiels reconnus pour les films et les séries.
- Recherche des sources sans identifiant TMDB et recherche dans les plateformes améliorées.
- Anciens rejets réexaminés automatiquement, sans réimporter les sources.
- Dates de synchronisation conservées lors des migrations du catalogue.

- TV : filtres et recherche restent visibles au défilement ; Retour retrouve les filtres sans déplacer les cartes.
- Recherche et boutons alignés sur une hauteur commune de 48 dp.
- Mobile : en-tête défilant et recherche compacte.

- Espace adulte : retiré des séries, zapping haut/bas rétabli sur TV et retour de page stabilisé.
- BRUT X reclassé hors de l’espace adulte ; classification fondée sur les catégories fournisseur.
- Disponibilité des sagas corrigée, avec prise en charge des libellés Star Wars comportant un numéro d’épisode.
- Migration automatique du catalogue existant, sans nouvel import.

- Les films sont aussi retrouvés grâce à l’identifiant TMDb transmis par le fournisseur, même si son titre ou son année varie.
- Les versions des catégories françaises sont privilégiées et le titre est vérifié avant d’associer une source.

- Qualité réellement lue affichée avec les commandes du lecteur.
- Logos centrés sur un fondu sombre dans les cartes horizontales ; titre texte conservé uniquement sous la carte et jaquettes verticales inchangées.
- Logos préchargés, cache partagé et priorité aux images des titres.
- Accueil plus réactif, rubriques conservées pendant l’actualisation et lectures redondantes réduites.
- Historique : date de visionnage et numéro de saison/épisode sous le titre, dans la carte.
- Dernière saison regardée présélectionnée et centrée ; navigation des fiches acteur améliorée.
- Espace adulte : catégories reclassées avec des marqueurs plus précis, sans réimporter les sources.
- Catalogue tolérant aux limites TMDB, zapping plus réactif et mémoire libérée entre les recherches.
- Chaînes de tous les pays de retour dans TV en direct ; sur téléphone, la liste garde sa position au retour d’une fiche.

Les mises à jour de production conservent vos sources, profils, favoris et historique.

Une licence Aster est nécessaire pour activer l’application ; elle est vérifiée en ligne à chaque démarrage. Les périodes d’essai sont gérées par Keygen, avec la clé de licence fournie.
Aster ne fournit aucun abonnement ni flux IPTV : chaque utilisateur configure ses propres sources Xtream Codes.

Les versions de production proposent les mises à jour dans **Paramètres › Mise à jour → Vérifier les mises à jour**. Le téléchargement est vérifié avant l’installation, puis Android ou Fire OS demande une confirmation.
Les installations de test debug utilisent une autre signature et ne peuvent pas être remplacées directement par ces APK de production.

Ce dépôt contient uniquement les APK de production, leurs manifestes et leurs notes de version. Les sources et les clés de signature ne sont pas publiées.
