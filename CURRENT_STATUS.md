# CURRENT_STATUS — lokweb.lu

Point fait le 5 décembre 2026 (00 h 10)

## Travail fait (branche `feat/abonnement-sans-frais-3-formules`)
- Accueil : suppression des 290 € et nouvelle promesse « Votre site professionnel livré en 7 jours. Zéro frais de création. Vous ne payez que l'abonnement. »
- Section Schmoëtt : la phrase d'avertissement est remplacée par « l'exemple exact de l'abonnement Business ».
- Tarifs : grille en 3 colonnes (Présence 59,90 € / Business 99,90 € mis en avant / Croissance 199,90 € HT/mois), « 0 € de création » sur chaque formule.
- Étapes, questions fréquentes (nouvelle question « Quelle formule choisir ? »), description Google et partages, données structurées : alignés sur le nouveau modèle.
- Formulaire : le bouton de chaque formule indique la formule choisie dans la demande reçue.
- CGV, articles 2, 3, 4, 6, 7 et 8 : alignées (plus de mise en service, trois formules, frais Stripe et budget Google à la charge du client).
- `CONTENT.md` et `CLAUDE.md` resynchronisés.
- Ajout le 4 déc. 2026 au soir : engagement de 6 mois pour Business et Croissance, affiché sur les cartes, dans la note sous la grille, dans les questions fréquentes, dans le formulaire et dans les CGV (articles 3 et 10). Le badge « Résiliable chaque mois » de la section À propos devient « 0 € de création ».

- Ajout du 4 déc. 2026 à 23 h 50 : premier mois payé à la signature par Stripe. Mis à jour dans les tarifs, les étapes, les questions fréquentes, le formulaire et les CGV (articles 4, 6 et 8).
- 4 déc. 2026, 23 h 55 : mis en ligne en production sur lokweb.lu et www.lokweb.lu (vérifié : plus de 290 €, trois formules affichées).
- 5 déc. 2026 : validation tacite à 15 jours ajoutée (CGV, article 6 ; étape 4 du site).
- 5 déc. 2026, 00 h 15 : CGV — clients professionnels sans droit de rétractation (article 1), mois restants exigibles si le paiement échoue sans régularisation sous 8 jours (article 10).

## Tests
- Plus aucune mention de 290 € ni de « Business Local » dans le site.
- Captures ordinateur (1366 px) et téléphone (390 px) vérifiées. Sur téléphone, les formules sont empilées et Business est bien en deuxième position, mise en avant.
- Aucune erreur JavaScript. Le choix d'une formule s'affiche bien dans le formulaire de contact.

## Blocages / à faire
- CGV à faire relire par un avocat avant le premier client : premier mois à la signature, 6 mois, validation tacite à 15 jours, Stripe et budget Google.
- À construire au premier client Business : suspension automatique si le prélèvement Stripe échoue.
