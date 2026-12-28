# Journal des changements

## 0.9.3 — 2026-12-28

Un panier de 35 € indiqué « partiellement soumis » était proposé intégralement en primes. La vérification attend désormais le détail des deux parts. Les montants de paie ne changent pas. Cette correction concerne uniquement les propositions de lecture.

## 0.9.2 — 2026-12-28

Un panier de 20 € marqué « non soumis » était proposé en primes. Il est désormais proposé en frais, même avant le brut. Le détail explique le classement et renvoie aux sources officielles. Les formules de paie et les bulletins déjà enregistrés restent inchangés.

## 0.9.1 — 2026-11-16

On trouve Paie Juste plus clairement dans une recherche, et une page explique comment vérifier sa fiche. Les montants de paie ne changent pas.

- Le titre et la description disent à quoi sert l'appli. Un aperçu (image, titre) est prêt pour un partage.
- Page « Vérifier sa fiche de paie » : heures, bulletin, réclamation, questions fréquentes, bouton pour ouvrir l'appli.
- Fichiers pour les moteurs de recherche : robots.txt, plan du site, clé IndexNow.

## 0.9.0 — 2026-11-12

Ma paie en 3 pages courtes, l'exemple qui s'efface tout seul, et les montants corrigeables. Les règles de calcul ne changent pas.

- Ma paie a 3 onglets en haut : « 📊 Résultat » (verdict, réclamation, En bref, lignes qui ne vont pas), « 📄 Ma fiche » (ajouter ou vérifier une fiche de paie, saisie à la main) et « 🔍 Détails » (net, heures par semaine, calcul, primes). Moins de défilement.
- Dans « Ligne par ligne », seules les lignes qui posent problème sont détaillées. Les lignes justes tiennent en une ligne.
- Le mode exemple se ferme tout seul dès qu'on met un vrai document (photo ou PDF) : la fiche est vérifiée avec vos vraies données.
- « ✏️ Un montant est faux ? Corriger » : chaque montant lu sur la fiche est modifiable. « 🔄 Recalculer » refait la vérification, et le montant reste marqué « corrigé par vous ».
- Mois en cours sans fiche : la prévision du net s'affiche dans Résultat.
- Bouton « ✖ Quitter l'exemple » dans le bandeau jaune, toujours visible : un geste pour revenir à ses vraies données.
- « 🗑️ Supprimer cette fiche de paie » (onglet Ma fiche) : une fiche gardée par erreur s'enlève. La suppression reste tracée (correction scellée avec motif), rien ne s'efface en cachette.
- Les montants ne se coupent plus sur deux lignes. Vérifié sans débordement à 390 px, avec deux polices différentes.

## 0.8.1 — 2026-11-12

Des écrans rangés dans l'ordre où on les lit. Les montants de paie ne changent pas.

- Ma paie : le résultat d'abord (« L'agence vous doit … » ou « Tout est en ordre »), juste dessous le bouton « ✉️ Préparer ma réclamation », puis « En bref » et le « Ligne par ligne ».
- « Ligne par ligne » se lit sans faire glisser un tableau : une ligne par élément avec « ✅ juste » ou « il manque X € ». Les lignes à 0 € disparaissent.
- Le détail (net, heures par semaine, calcul, saisie à la main, primes) est rangé sous « Pour vérifier en détail ». Le bloc du net est désormais bien fermé (il débordait de sa carte).
- Une fiche qui vient d'être lue s'affiche en premier.
- Réclamer : choix du courrier en 4 grosses cases avec le bon ordre (« 1. Demande polie », « 2. Lettre ferme »…). On demande le nom et l'adresse avant la lettre s'ils manquent. Les contacts d'aide sont repliés. Fini le gros bandeau rouge.
- Mes heures : journée commencée sans départ, message calme (« Arrivée notée à 7 h 30. Choisissez l'heure de départ ») et bouton « Enregistrer ma journée », sans demander de motif.
- En haut : « 🔒 Protégé » au lieu de « 108 sceaux », et le sous-titre disparaît sur petit écran. Dates du contrat en français (05/10/2026).

## 0.8.0 — 2026-11-12

Un seul bouton pour tous les papiers. Les montants de paie ne changent pas.

- Partout le même gros bouton : « 📄 Ajouter ma fiche de paie ou mon contrat », photo ou PDF, plusieurs pages d'un coup.
- L'appli reconnaît toute seule le document (règles simples, sans IA) : une fiche de paie va dans Ma paie avec la vérification, un contrat va dans Contrat avec les cases pré-remplies.
- En cas de doute, elle demande en deux gros boutons : « Ma fiche de paie » ou « Mon contrat ». Photo illisible : elle dit comment la reprendre.
- Pendant la lecture, un écran « ⏳ Je lis votre document… » avec la progression, en français.
- PDF scanné : toutes les pages sont lues (jusqu'à 6), plus seulement la première.
- Accueil : on commence par le document, pas par un formulaire. Contrat : le long formulaire reste replié derrière « Je n'ai pas le document : remplir à la main ».

## 0.7.3 — 2026-11-11

Le détail de la fiche de paie, ligne par ligne. Les montants de paie ne changent pas.

- Après la vérification, un tableau « Ce que j'ai touché » : heures payées, heures normales et sup, congés pris, panier, trajet, transport, intempéries, chacun avec quantité × taux et montant, puis brut, net avant impôt et net payé.
- Une indemnité absente (fin de mission, congés payés) y apparaît en ⚠️ avec le montant estimé.
- Le détail est gardé avec le bulletin et reste visible dans « En bref ».

## 0.7.2 — 2026-11-11

Fiche de paie d'agence d'intérim : lecture juste, et plus de faux écarts. Les montants de paie ne changent pas ; la vérification signale en plus une indemnité de fin de mission absente.

- Cause 1 : la colonne « Calendrier » (« M 07 8,00 ») était prise pour le montant de la ligne. Elle est maintenant ignorée.
- Cause 2 : « Hrs normales », « Hrs Sup », « Hrs Congés payés » n'étaient pas reconnus. Ils le sont (salaire de base, heures sup, congés pris).
- Cause 3 : panier et trajet « soumis » (dans le brut) étaient comptés comme frais. Ils comptent maintenant dans le salaire.
- Cause 4 : le net lu était parfois un total de l'employeur. Le net est le premier montant après « Net à payer ».
- Cause 5 : la période écrite sur deux lignes et la page en double (original + copie) faussaient le mois et les totaux. Corrigé.
- Cause 6 : sans contrat, un bulletin d'intérim était pris pour un CDI. L'intérim est reconnu (convention, code 7820Z, « fin de mission »).
- Cause 7 : des frais lus sur le bulletin donnaient un faux écart (« attendu 0 € »). Sans heures notées ou sans montant attendu, il n'y a plus de comparaison.
- Nouveau : si le contrat finit dans le mois et que l'indemnité de fin de mission manque, l'appli l'indique « ⚠️ à vérifier » avec le montant estimé (elle peut arriver sur le bulletin suivant).
- Ma paie reste sur le mois du bulletin gardé, et « En bref » affiche le brut et le net du bulletin quand aucune heure n'est notée.

## 0.7.1 — 2026-11-11

Correction : fiche de paie en PDF lue avec des chiffres au hasard. Les montants de paie ne changent pas.

- Cause : beaucoup de logiciels de paie écrivent chaque case du tableau à part, colonne par colonne, sans espace. L'appli lisait le texte dans l'ordre du fichier : les libellés d'un côté, les montants de l'autre, ou des nombres collés entre eux (« 151,6712,0200 »).
- Correction : chaque ligne est reconstruite d'après la position du texte sur la page (de haut en bas, puis de gauche à droite), avec un espace entre deux cases et jamais deux nombres collés.
- Nouveau test : un PDF écrit colonne par colonne (`tests/fixtures/bulletin-cases.pdf`, généré par `bulletin-cases.py`) est lu dans le navigateur.

## 0.7.0 — 2026-11-11

La fiche de paie se vérifie toute seule. Les montants de paie ne changent pas.

- Ma paie : un gros bouton « 📷 Vérifier ma fiche de paie ». Photo → lecture sur le téléphone → verdict immédiat (« ✅ Tout est bon » ou « ❌ Il manque environ X € »), avec une ligne ✅ / ❌ par contrôle. Plus de cases à cocher.
- Contrôles faits avec les seuls chiffres du bulletin : taux horaire face au SMIC du mois, indemnité de fin de mission ou de contrat à 10 %, congés payés à 10 % (IFM comprise en intérim).
- Si le brut lu ne correspond pas à la somme des lignes lues, l'appli dit « Photo mal lue » et n'annonce aucun montant dû.
- « ✅ Garder ce bulletin » l'enregistre (scellé) en un geste. Sans contrat, l'appli en crée un à partir du bulletin (type deviné grâce à l'IFM, taux = base / heures), à compléter ensuite.
- La saisie à la main reste possible, repliée sous « Mon bulletin, à la main ».

## 0.6.0 — 2026-11-11

Deux contrôles de sécurité. Les montants de paie ne changent pas.

- Ma paie : alerte si le taux horaire du contrat est sous le SMIC du mois (12,02 € de janvier à mai 2026, 12,31 € depuis le 1er juin 2026), avec l'écart par heure. C'est une alerte, pas un montant réclamé : un apprenti ou un salarié de moins de 18 ans peut légalement être payé moins.
- Les taux codés (SMIC, cotisations 2026) ont maintenant une date de validité : le 31/12/2026. Après cette date, Ma paie prévient que les montants peuvent être faux, et les tests automatiques échouent tant que les nouveaux taux ne sont pas vérifiés.

## 0.5.0 — 2026-11-11

Ne plus rien perdre si le téléphone casse. Les montants de paie ne changent pas.

- Mes données : « 💾 Sauvegarde chiffrée ». Un fichier unique, chiffré sur le téléphone (AES-256-GCM, clé PBKDF2-SHA-256 à 600 000 itérations tirée d'un code de 8 caractères minimum). Il contient tout le journal scellé et les réglages. Sur Android, il s'envoie où l'on veut (Drive, e-mail…) ; sinon il est téléchargé.
- Restauration : code demandé, chaîne d'empreintes vérifiée avant de remplacer quoi que ce soit. Un mauvais code ou un fichier modifié sont refusés.
- Mes heures : un rappel s'affiche si la dernière sauvegarde date de plus de 30 jours.
- Correction : les horaires habituels (« comme d'habitude ») et l'heure du rappel sont relus à l'ouverture de l'appli. Ils étaient perdus au redémarrage depuis la 0.4.0.

## 0.4.0 — 2026-11-10

Plus rapide, plus clair. Les montants de paie ne changent pas.

- Mes heures : un bouton « ✔ Aujourd'hui comme d'habitude » enregistre la journée en un geste avec vos horaires habituels. Les autres horaires restent accessibles en dessous.
- Look clair et simple : fond blanc, texte foncé, jaune réservé aux boutons.
- Ma paie : bouton « 📷 Photo ou PDF de ma fiche de paie ». La lecture se fait sur le téléphone (OCR embarqué). Les montants trouvés (heures, base, heures sup, primes, IFM, ICCP, frais) sont proposés avec leur ligne d'origine, à cocher puis à enregistrer. Le brut et le net lus servent à vérifier.
- Ma paie : un résumé « En bref » en tête (heures, heures sup, brut, net à recevoir, état du bulletin). Le détail semaine par semaine, le calcul ligne par ligne et les primes sont repliés.

## 0.3.0 — 2026-11-10

« Je travaille, je note mes heures, Paie Juste vérifie ma paie. » Les montants de paie ne changent pas.

- L'onglet « Pointer » devient « Mes heures ». Le chronomètre, les boutons Début / Pause / Fin, le GPS et le pointage en direct disparaissent de l'écran.
- Ma journée : jour, arrivée, départ, pause, total, puis un seul bouton « Enregistrer ma journée ». Les heures se choisissent dans des listes en 24 h (plus de « AM / PM », quel que soit le téléphone). Le jour se choisit dans une liste en français (« Aujourd'hui », « Hier »…).
- Ma semaine : du lundi au dimanche, total et heures sup, avec les semaines précédentes.
- Mes journées : l'historique. Modifier ou supprimer une journée demande un motif. L'ancienne version reste, barrée, dans le journal scellé.
- Les anciens pointages en direct restent lus. Une journée incomplète (départ manquant) est signalée et se complète depuis le formulaire.

## 0.2.0 — 2026-11-10

Plus simple au quotidien. Les montants de paie ne changent pas.

- Pointer : nouvelle carte « Ma journée ». On note le début, la fin et la pause une fois par jour, au lieu de quatre boutons. Les pointages sont scellés comme avant et marqués « journée saisie ».
- Rappel du soir : un lien crée dans Google Agenda un rappel chaque soir de semaine, et un autre le dernier jour du mois pour vérifier la paie. Un fichier .ics est proposé pour les autres agendas. C'est l'agenda du téléphone qui envoie la notification.
- Bandeau après 17 h si rien n'est noté pour aujourd'hui.
- Bouton « Voir le détail de mon salaire du mois » en haut de l'onglet Pointer.

## 0.1.2 — 2026-11-10

Sans changement des montants de paie.

- Onglet Réclamer : nouveau courrier « ④ Mes données (RGPD) ». Il demande à l'employeur ou à l'agence une copie des relevés d'heures et des éléments de paie (article 15 du RGPD), sans réclamer de montant.
- Nouveau test `npm run test:urssaf` : compare le net de Paie Juste au moteur officiel de l'Urssaf (`modele-social` 11.1.0), à chaque passage de la CI. Ce moteur n'est pas embarqué dans l'application.

## 0.1.1 — 2026-11-10

Durcissement, sans changement des montants de paie.

- Tests supplémentaires sur les règles (temps partiel, frontières de mois, majorations, IFM, ICCP, arrondi, entrées vides).
- Couverture mesurée sur `js/calc.js`, `js/compute.js` et `js/contrat-parse.js`.
- ESLint, Prettier et vérification de types (`tsc --noEmit`) sur le moteur.
- Content-Security-Policy, empreintes SHA-256 des bibliothèques embarquées, test du renouvellement du cache du service worker.
- Contraste, débordements à 390 px, Lighthouse mobile.
- Documentation : architecture, sécurité, correspondance règles / tests.

## 0.1.0 — 2026-11-10

Première publication. Pointeuse, estimation de paie, comparaison au bulletin, brouillon de réclamation. Hors ligne, sans compte, licence MIT.
