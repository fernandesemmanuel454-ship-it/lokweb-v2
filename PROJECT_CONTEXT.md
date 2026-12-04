# PROJECT_CONTEXT — lokweb.lu

Dernière mise à jour : 5 décembre 2026

## Faits vérifiés
- Site vitrine de LokWeb en HTML/CSS/JS sans framework, déployé par Vercel depuis la branche `main` du dépôt GitHub `lokweb-v2`.
- Textes de référence : `CONTENT.md`. Conditions : `cgv.html`. Règles de design et d'écriture : `CLAUDE.md`.
- Au 4 décembre 2026, LokWeb n'a aucun client payant.

## Décisions (historique)
- 11 sept. 2026 : offre unique « Business Local » à 290 € HT de mise en service, puis 99 € HT/mois.
- 4 déc. 2026 : nouveau modèle, 0 € de création. Trois abonnements sans engagement : Présence 59,90 €, Business 99,90 € (mis en avant), Croissance 199,90 € HT/mois. Les frais de paiement Stripe et le budget publicitaire Google restent à la charge du client.
- 4 déc. 2026 (soir) : engagement minimum de 6 mois pour Business et Croissance (formules avec boutique en ligne), compté à partir de la mise en ligne validée. En cas d'arrêt avant, les mois restants jusqu'au 6e sont dus. Présence reste sans engagement.
- 4 déc. 2026 (23 h 50) : le premier mois de l'abonnement choisi se paie à la signature, par Stripe. Il compte dans les 6 mois et n'est pas remboursé si le client abandonne en cours de création. Argument commercial : « Aucun frais de création, vous payez juste votre premier mois d'abonnement pour lancer la machine ».
- 4 déc. 2026 : règle de production Business, aucun sur-mesure. On clone la base Schmoëtt (Vercel + Stripe + Apple Pay) et on change seulement la charte, le logo et les produits. Objectif : moins de 8 h par boutique, soit environ 54 €/h sur 6 mois.
- 4 déc. 2026 : à construire au premier client Business : la suspension automatique du site ou de la boutique si le prélèvement Stripe échoue ou est bloqué. L'article 9 des CGV autorise déjà la suspension après notification.
- 5 déc. 2026 : CGV, article 1 — exclusion explicite du droit de la consommation et du droit de rétractation (clients professionnels uniquement). Article 10 — en cas de suspension pour défaut de paiement non régularisé sous 8 jours, les mois restants jusqu'au 6e deviennent exigibles. On n'a pas repris le texte « sans mise en demeure » proposé par une autre IA : on garde une notification avec 8 jours pour régulariser, plus solide devant un juge.
- 5 déc. 2026 : ajout de la clause de validation tacite à 15 jours (CGV, article 6 ; étape 4 sur le site).
- 4 déc. 2026 : le badge de la formule Business affiche « Recommandé » et non « Le plus choisi ». Il n'y a encore aucun client, donc « Le plus choisi » serait une affirmation fausse.
- 4 déc. 2026 : le H1 d'accueil reste orienté bénéfice client (règle de `CLAUDE.md`). La promesse « livré en 7 jours / zéro frais de création » est placée juste en dessous, en gros.

## Hypothèses à vérifier
- Le modèle 0 € de création + sans engagement attire assez de clients et en garde assez pour être rentable.
- Business à 99,90 €/mois peut inclure un parcours de commande complet du niveau de schmoett.lu.

## Problèmes ouverts
- Les CGV modifiées le 4 déc. 2026 doivent être relues par un avocat luxembourgeois avant le premier client.
- Réglé le 4 déc. 2026 : le premier mois est payé à la signature.
- Réglé le 5 déc. 2026 : validation tacite après 15 jours calendaires sans réponse à une version envoyée (CGV, article 6). La date de mise en ligne fait alors démarrer l'abonnement et les 6 mois. Chaque envoi de version doit rappeler ce délai par écrit.
- La clause des 6 mois (article 10 des CGV) doit être validée par un avocat luxembourgeois.
