# Pointage chantier — version hors ligne (tablette Android)

Appli autonome : pas de compte Claude, pas d'internet sur le chantier.
Les pointages et signatures restent **uniquement sur la tablette**.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | L'appli |
| `sw.js` | Permet à l'appli de s'ouvrir sans réseau |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Icône et installation sur l'écran d'accueil |

## 1. Mettre l'appli en ligne (une seule fois, depuis un PC)

L'hébergement ne sert qu'à **livrer l'appli** à la tablette. Aucune donnée de pointage n'y est envoyée.

Méthode simple, Netlify Drop (gratuit) :
1. Sur le PC, aller sur **app.netlify.com/drop** et créer un compte gratuit.
2. Glisser-déposer **le dossier entier** (les 5 fichiers) dans la page.
3. Netlify donne une adresse du type `https://nom-au-hasard.netlify.app`. La noter.

Alternative : GitHub Pages, ou un serveur web Ensio en HTTPS (demander au service informatique).

## 2. Installer sur la tablette (avec réseau, une seule fois)

1. Ouvrir **Chrome** sur la tablette et aller à l'adresse notée.
2. Menu ⋮ → **Installer l'application** (ou « Ajouter à l'écran d'accueil »).
3. Ouvrir l'appli **depuis son icône**, puis la fermer et la rouvrir une fois.
4. Tester : mettre la tablette en **mode avion**, rouvrir l'appli → elle doit s'afficher normalement.

## 3. Utilisation au quotidien

- **Arrivée** : nom, prénom, société, signature.
- **Première arrivée d'une personne sur le chantier** : deux cases, **Accueil sécurité fait** et **Carte BTP vérifiée**. La case carte BTP n'apparaît qu'à cette première arrivée ; ensuite c'est mémorisé.
- Si l'accueil n'a pas été coché, il est redemandé aux arrivées suivantes. Si la carte n'a pas été cochée, un badge orange le rappelle dans le journal ; on régularise en touchant la ligne de la personne.
- Toujours ouvrir l'appli **depuis l'icône**, jamais en navigation privée.
- **Sortie temporaire** (pause déjeuner, fournitures / dépôt) : bouton **Départ** → la personne → un des deux gros boutons orange. Un appui, sans signature. Elle passe « En pause ».
- **Retour de pause** : bouton **Arrivée** → son nom apparaît en haut (« De retour de pause ? ») → un appui.
- Si la personne part en fin de journée sans être revenue, son départ définitif (avec signature) clôt la pause. Les pauses sont **déduites** de sa durée de présence (journal, PDF du jour, Excel).
- **Réglages** : envoi de la journée et du mois, sauvegarde, restauration, logos, espace conducteur.

## 3 · V2.1. Nouveautés

- **Quart d'heure sécu et événement à une date passée** : date et heure modifiables (pas de date future). Pour un quart d'heure d'un jour passé, l'appli propose les personnes pointées ce jour-là, émargement par simple coche.
- **Sociétés** : à la saisie, un nom déjà connu écrit autrement (majuscules, accents, SAS, SARL…) est remplacé par l'orthographe existante. Réglages → Sociétés → Gérer les sociétés (code) : doublons probables, fusion sous un seul nom partout (pointages, personnes et titres, ¼ h, événements, engins, GNR). Envoyer une sauvegarde avant : la fusion ne s'annule pas.
- **Confirmations** (suppressions, fusion, restauration) affichées dans l'appli.

## 3 · v20. Nouveautés

- **Nouveau nom : eQuality**, nouvelle icône (casque + coche). L'adresse de l'appli ne change pas.
- **Accueil réservé au pointage.** Menu en haut à droite : Engins · GNR, ¼ h sécu, Déchets, Événements, Réglages. Un point rouge signale une action à faire. Chaque page se consulte librement ; le code responsable est demandé pour enregistrer ou modifier (valable 15 min, « Verrouiller maintenant » dans Réglages).
- **Carburant GNR** (page Engins · GNR) : mise en service de la cuve (capacité, compteur du pistolet, jauge), pleins au compteur totalisateur avec compteur horaire, livraisons, relevé de jauge de fin de mois, alerte sous 20 %, sorties non enregistrées repérées. Onglet « Carburant GNR » et 2 tuiles dans le rapport mensuel.
- **Benne 4 flux** : seul le tonnage total est obligatoire, le détail par matière est facultatif.
- **Bac tout-venant 240 L retiré** des choix (les saisies existantes restent dans l'historique).

## 3 · v19. Nouveautés

- **Suivi des engins** (espace conducteur) : « Arrivée d'un engin » → type, entreprise qui le gère, n° de parc, dates d'arrivée et de départ, date du dernier rapport de VGP (périodicité proposée : 6 mois pour le levage, 12 mois sinon, modifiable) et contrôle d'arrivée. Une case non cochée = « contrôle incomplet ». Alerte sur l'accueil un mois avant la VGP. Nouvel onglet « Engins » dans le rapport du mois.
- **Page de garde « Rapport mensuel HSE »** (A4 portrait) en premier onglet du rapport du mois. À remplir une fois : Réglages → « Page de garde du rapport mensuel » (lieu, client, consortium, établi par) → Enregistrer.

## 3 · v18. Nouveautés

**Code conducteur / responsable de site : `1909`** (à ne pas afficher sur le chantier). Une fois saisi, il reste valable 15 minutes.

- **Titres à la première arrivée** : bloc « Conduite d'engins, habilitations, AIPR » → **Saisir**.
  - *Conduite d'engins* : CACES (recommandation → catégorie → date de fin) ; l'autorisation de conduite de l'employeur est cochée d'office sur chaque ligne (décocher si l'engin n'y figure pas) ; engins sans CACES ; une date de fin d'autorisation facultative.
  - *Habilitation électrique* : symboles + date de fin. *AIPR* : oui / non. Bouton **Aucun titre** pour un manœuvre ou un visiteur.
  - Alertes non bloquantes : rouge = expiré, orange = autorisation de conduite manquante, jaune = expire sous 60 jours. Visibles à l'arrivée, dans le journal et la fiche de la personne.
  - Les intervenants déjà connus se voient proposer le bloc tant que leurs titres ne sont pas renseignés ; on peut aussi les saisir en touchant leur ligne dans le journal.
- **Sortie par le responsable de site** (personne partie sans émarger) : **Départ** → la personne → cocher « Sortie faite par le responsable de site (sans émargement) » → code → **Valider**. Pour un oubli d'un jour précédent : toucher la ligne « Non pointé » dans le journal → même case → heure → Enregistrer. Ces sorties restent comptées dans « Départs sans émargement ».
- **Espace conducteur** (Réglages → Espace conducteur, code) :
  - **Quart d'heure sécu** : thème, animateur, chaque présent signe en touchant son nom, signature de l'animateur. Objectif : au moins 1 par mois. PDF d'émargement envoyable.
  - **Enlèvement de déchets** : benne 4 flux (n° de bordereau obligatoire, puis 4 tonnages bois / métal / plastique / carton à réception du ticket), bac tout-venant 240 L (nombre de bacs, sans pesée), câbles en recyclage (poids à réception du ticket), déchets dangereux (BSD Trackdéchets obligatoire).
  - **Événements** : 8 catégories (situation dangereuse, acte dangereux, presqu'accident, accident sans arrêt, accident avec arrêt, accident environnemental, dommage matériel, non-conformité HSE), société, une ligne ; jours d'arrêt à compléter plus tard.
- **Rapport mensuel (Excel)** : bloc « Prévention, sécurité & environnement » dans le tableau de bord, onglets **Prévention et environnement**, **Événements**, **Titres et habilitations** (personnes présentes dans le mois, état de chaque titre à leur dernier jour de présence). La feuille de présence du jour ne change pas.

## 3 bis. Envoyer les documents

Les deux envois sont dans **Réglages → Envoyer**, un fichier chacun. Choisis d'abord le **jour** ou le **mois** voulu (par défaut : le jour affiché dans le journal) ; on peut ainsi renvoyer n'importe quel mois passé, par exemple août :
- **Réglages → Envoyer la journée** : la feuille de présence signée du jour affiché, en PDF.
- **Réglages → Envoyer le mois** : le tableau de bord du mois en **Excel**. Android ne laisse pas une appli web joindre un Excel automatiquement : le fichier est enregistré dans *Téléchargements*, puis Gmail s'ouvre ; il suffit de l'ajouter avec le trombone 📎.

Toucher le bouton prépare le fichier, puis toucher **Envoyer** ouvre le menu de partage → choisir **Gmail**. Sans réseau, Gmail garde le mail dans la boîte d'envoi et l'envoie dès que la tablette capte.

**Envoi du soir** : à partir de 17 h, au dernier départ pointé, « Envoyer la journée » s'ouvre tout seul (une fois par jour).

Astuce : configurer sur la tablette un compte Gmail dédié au chantier, et s'envoyer les mails à soi-même.

## 3 ter. Logos et tableau de bord

- **Logos** : le logo **Ensio** est intégré à l'appli (accueil et exports). Dans **Réglages → Logos**, ajoute le logo du **partenaire consortium** et celui du **client** (image PNG ou JPG). Ils apparaissent en haut du PDF du jour et de l'Excel, dans l'ordre Ensio · partenaire · client, et sont inclus dans la sauvegarde.
- L'**Excel du mois** (et son équivalent PDF envoyé par « Envoyer le mois ») s'ouvre sur le **Tableau de bord** : 8 indicateurs (heures de présence du chantier, intervenants, jours d'activité, effectif moyen et pic, accueils sécurité du mois, cartes BTP vérifiées, départs sans émargement, présence moyenne d'une société), un graphique des heures de présence par entreprise, un graphique de l'effectif par jour, puis le détail par entreprise et par jour. Les tuiles orange signalent ce qui est à régulariser.
- **Heures de présence** = pour une société, un jour donné : de l'arrivée de sa première personne au départ de sa dernière personne. Ce n'est pas la somme des heures de ses intervenants. Pour le chantier : de la première arrivée au dernier départ de la journée.
- Les onglets **Historique** (avec signatures) et **Synthèse sociétés** sont inchangés.

## 4. Sauvegardes (important) — bouton Réglages

Si la tablette est perdue, cassée ou réinitialisée, ou si les données de Chrome sont effacées, **tout est perdu** sans sauvegarde.

- **Réglages → Envoyer la sauvegarde** → Gmail : le fichier `sauvegarde_<chantier>_<date>.txt` part par mail. C'est la méthode conseillée.
- **Réglages → Télécharger** : le même contenu en `.json` dans *Téléchargements*, à copier sur un PC.
- Rythme conseillé : **chaque semaine**. L'appli affiche un rappel au-delà de 7 jours.

Restaurer (nouvelle tablette ou après effacement) : **Réglages → Restaurer** → choisir le fichier `.txt` ou `.json`.
⚠ La restauration **remplace** tout ce qui est sur la tablette.

## 5. Mettre à jour l'appli

1. Remplacer **tous les fichiers** du site (au minimum `index.html` et `sw.js`) par ceux du nouveau zip.
2. Attendre **10 minutes** (le temps que l'hébergeur publie).
3. Vérifier dans Chrome : ouvrir `https://…/sw.js` → la 3e ligne doit afficher la nouvelle version (ex. `pointage-v18`).
4. Sur la tablette, avec réseau : ouvrir l'appli, la **fermer complètement** (écran des applis récentes → glisser), la rouvrir. Répéter une fois.
5. Contrôle : **Réglages** → en bas, « Version de l'appli ».

Les données de la tablette ne sont pas touchées par une mise à jour. À partir de la v10, l'appli prend d'elle-même la dernière version dès qu'elle a du réseau.

## Limites

- Une tablette = un registre. Pas de synchronisation entre appareils.
- Stockage limité par l'espace libre de la tablette (largement suffisant pour plusieurs années sur un chantier courant).
- Les signatures sont des données personnelles : tablette verrouillée par code, sauvegardes rangées dans un espace non public.
