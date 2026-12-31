RELEVÉ PS — VERSION 1 — PROTOTYPE HORS CONNEXION

FONCTIONNALITÉS INCLUSES
- Création d’un chantier à partir de son adresse uniquement ; un relevé local distinct par chantier.
- Stockage local hors connexion avec IndexedDB.
- DN PS : 20, 25, 32, 40, 50, 65, 80, 100, 125 et 150.
- Codes matériel : RU, VB, PAP, TA, CIRC, SERV, BRD, CLAP, RUBBER, VVOL, FIL, COMP, PMP et DETR.
- TAILLE : de 0 à 6.
- Numérotation automatique des lignes ; le numéro de ligne correspond au numéro du matériel.
- DN et TAILLE conservés après l’enregistrement, mais modifiables ; TYPE réinitialisé après chaque saisie.
- Confirmation d’enregistrement non bloquante, dernières saisies, modification par ligne et recherche par numéro de ligne.
- Annulation de la dernière saisie, clôture/réouverture du relevé et export CSV.
- Cache du service worker pour rouvrir l’application hors connexion après un premier chargement en ligne réussi.

LIMITES IMPORTANTES
Ce prototype fonctionne localement. Il n’est pas encore installé sur l’iPhone et n’est pas encore connecté à Google Sheets. Le compteur de synchronisation est provisoire tant que le système de synchronisation Google Sheets n’est pas configuré. L’export CSV ne constitue pas une synchronisation automatique. Les données sont stockées dans le navigateur, sur cet appareil ; l’effacement des données du site ou du stockage du navigateur peut supprimer les relevés locaux. Effectuez régulièrement des sauvegardes pendant les essais.

CONDITIONS D’INSTALLATION
Une application web progressive (PWA) doit être hébergée en HTTPS (ou sur localhost pour le développement) avant de pouvoir être installée depuis Safari et utiliser son service worker hors connexion. Ouvrir l’adresse hébergée dans Safari, toucher Partager, puis « Sur l’écran d’accueil ». Le premier chargement doit être effectué avec une connexion Internet afin de mettre les fichiers en cache. Ensuite, l’interface et les relevés enregistrés pourront être utilisés hors connexion.
