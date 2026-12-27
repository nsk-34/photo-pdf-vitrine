# NSK Tools — outils documentaires en ligne

**NSK Tools** est un service web qui rassemble des outils de conversion et de traitement de photos, PDF, audio et texte. Le projet met l’accent sur le traitement local des fichiers : les opérations sont effectuées dans le navigateur, sans téléverser les documents vers le serveur.

## Outils disponibles

### Photos et images

- Convertir plusieurs photos en un PDF unique, ou générer un PDF par photo dans une archive ZIP.
- Réordonner les photos, les faire pivoter, prévisualiser le résultat, choisir le format A4 et la qualité d’export.
- Convertir, recadrer, redimensionner, agrandir par interpolation classique, faire pivoter ou retourner une image.
- Passer en noir et blanc, appliquer un flou ou ajouter un filigrane textuel.
- Traiter des images JPEG, PNG, WebP et HEIC/HEIF selon la compatibilité du navigateur et des décodeurs locaux.
- Compresser une image en JPEG avec choix de qualité et retrait des métadonnées de la sortie.
- Redimensionner plusieurs images en lot et télécharger les résultats dans une archive ZIP.

### PDF

- Assembler plusieurs PDF après prévisualisation, en choisissant leur ordre.
- Optimiser un PDF en mode standard, qui conserve le texte, ou en mode renforcé, qui transforme les pages en images.
- Extraire, supprimer, réorganiser, faire pivoter ou diviser des pages ; ajouter un filigrane aux pages choisies.
- Diviser un document en groupes de pages exportés dans une archive ZIP.

Le mode renforcé de compression est destiné notamment aux documents numérisés : il peut supprimer le texte sélectionnable, les liens, les annotations et certaines informations d’accessibilité. Les opérations de transformation appliquent des contrôles de structure et refusent certains fichiers protégés, signés ou interactifs ; ces contrôles ne constituent pas une analyse antivirus.

### Audio, texte et QR codes

- Découper un MP3 en chapitres à partir de repères temporels et assembler plusieurs MP3.
- Convertir un fichier audio décodable par le navigateur en MP3 ou WAV.
- Compter les mots et consulter des statistiques de texte, avec export d’un rapport texte.
- Générer un QR code statique à partir d’un texte ou d’une adresse, avec export en PNG ou SVG.

Les interfaces et les outils sont disponibles en français et en anglais.

## Traitement et confidentialité des fichiers

Les outils fonctionnent localement dans le navigateur : les fichiers sélectionnés et les résultats ne sont pas téléversés pour être traités par le serveur. Les brouillons temporaires utilisés lors d’un parcours de paiement peuvent être conservés dans le stockage local du navigateur pendant une durée limitée, puis supprimés à l’export ou à la demande.

Les limites de taille, de pages et de durée dépendent de l’outil et du navigateur. Certains formats, notamment HEIC/HEIF, peuvent nécessiter un décodeur local ou une solution de repli. Le résultat d’un traitement peut différer selon le fichier et le navigateur ; le mode de compression renforcée, par exemple, est avec perte.

## Fonctionnement du service

Le catalogue distingue les aperçus gratuits des exports disponibles avec un pass. Les accès sont associés au compte et vérifiés côté serveur avant le téléchargement officiel. Le service intègre un parcours d’achat via Stripe Checkout et un traitement des notifications de paiement signées. Les remboursements et litiges peuvent entraîner la révocation des accès concernés.

## Technologies

- Python et Django pour l’application web, le catalogue, les comptes et les paiements.
- JavaScript côté navigateur pour le traitement local des fichiers et les interfaces d’aperçu.
- SQLite pour les données du service.
- Stripe Checkout pour les paiements.
- Tests Django et scénarios navigateur pour valider les parcours et les outils.

## À propos de ce dépôt

Ce dépôt public présente les fonctionnalités du projet ; il ne contient pas son code source. Les fonctionnalités décrites correspondent au périmètre implémenté, avec les limites mentionnées ci-dessus. Les bibliothèques tierces conservent leurs licences respectives.
