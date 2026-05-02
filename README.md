Tu dois m’aider à configurer ou développer dans Odoo un processus complet de gestion des évaluations sportives pour la saison 2026-2027.

Contexte général :
Nous devons gérer des inscriptions de jeunes pour des évaluations sportives. Les évaluations se font généralement sur deux jours, pendant le premier week-end de juillet. Le système doit permettre de créer des plages horaires, d’assigner une école à une plage horaire, de gérer les inscriptions dans le CRM, d’envoyer les courriels appropriés, de générer les factures et de suivre le statut du jeune jusqu’au résultat final.

IMPORTANT POUR LA PÉRIODE DE TEST :
Tous les courriels doivent être envoyés uniquement à cette adresse :
aguay@decizif.com

Aucun courriel ne doit être envoyé à une autre adresse pendant les tests, même si le contact contient une adresse différente.

---

## 1. Gestion des plages horaires

Créer un système de plages horaires pour les évaluations.

Les évaluations auront lieu généralement sur deux jours, pendant le premier week-end de juillet.

Le système doit permettre de :
- Créer des plages horaires de 2 heures.
- Associer une école à une plage horaire.
- Associer une plage horaire à une évaluation sportive.
- Retrouver facilement, pour chaque école, la plage horaire prévue.

Exemple :
- École A → Samedi 4 juillet, 9h à 11h
- École B → Samedi 4 juillet, 11h à 13h
- École C → Dimanche 5 juillet, 9h à 11h

---

## 2. Formulaire d’inscription

Lorsqu’une personne remplit le formulaire d’inscription, Odoo doit automatiquement créer une opportunité dans le CRM.

La carte doit être placée dans la première colonne du pipeline :

**New**

Le formulaire doit contenir les informations nécessaires sur le jeune, le parent, le sport, l’école demandée et tout autre renseignement utile.

Ajouter aussi un champ interne, non visible par le client, pour identifier la saison :

**Saison : 2026-2027**

Ce champ doit être rempli automatiquement à la création de la demande.

---

## 3. Pipeline CRM

Créer ou adapter un pipeline CRM avec les étapes suivantes :

1. **New**
2. **Validé**
3. **Paiement reçu / Prêt pour évaluation**
4. **Évaluation complétée**
5. **Sélectionné**
6. **Non sélectionné**

---

## 4. Validation de la demande

À partir de l’étape **New**, un utilisateur interne doit pouvoir valider la demande.

Lorsqu’on valide la demande :
- On confirme le choix d’école.
- Le jeune devient officiellement un aspirant pour la saison 2026-2027.
- Le jeune est associé à l’école validée.
- La carte est déplacée dans l’étape **Validé**.

Lorsque l’école est validée, Odoo doit automatiquement générer une facture de 50 $ pour couvrir les frais d’évaluation.

La facture doit être envoyée avec un message bilingue français / anglais expliquant que la demande a été acceptée et que les frais d’évaluation doivent être payés.

Exemple de message à créer sous forme de template :

Français :
Votre demande d’évaluation a été acceptée. Veuillez acquitter la facture ci-jointe afin de confirmer la participation de votre enfant à l’évaluation.

Anglais :
Your evaluation request has been accepted. Please pay the attached invoice to confirm your child’s participation in the evaluation.

---

## 5. Paiement de la facture d’évaluation

Lorsque la facture de 50 $ est marquée comme payée dans Odoo :
- La carte CRM doit être automatiquement déplacée dans la troisième colonne : **Paiement reçu / Prêt pour évaluation**.
- Un reçu doit être envoyé.
- Un courriel doit être envoyé au parent avec la date, l’heure et les instructions pour l’évaluation.

La date et l’heure de l’évaluation doivent être déterminées automatiquement selon le lien entre l’école validée et la plage horaire assignée.

---

## 6. Courriels de rappel

Deux jours avant l’évaluation, Odoo doit envoyer automatiquement un courriel de rappel.

Le courriel doit contenir :
- Le nom du jeune.
- Le sport.
- L’école.
- La date et l’heure de l’évaluation.
- Les instructions spécifiques.
- Les informations importantes à savoir avant l’évaluation.

Le rappel doit être bilingue français / anglais.

Pendant la période de test, le rappel doit aussi être envoyé uniquement à :
aguay@decizif.com

---

## 7. Templates de courriels

Créer les templates de courriels nécessaires pour tout le processus.

Les templates doivent être bilingues français / anglais.

Créer des versions spécifiques par sport lorsque c’est requis.

Templates nécessaires :
- Confirmation de réception de la demande.
- Confirmation que la demande est validée.
- Envoi de la facture de 50 $.
- Confirmation de paiement / reçu.
- Convocation à l’évaluation.
- Rappel 2 jours avant l’évaluation.
- Résultat : joueur sélectionné.
- Résultat : joueur non sélectionné.
- Facturation finale pour les joueurs sélectionnés.

---

## 8. Résultat après l’évaluation

Après l’évaluation, un utilisateur interne doit pouvoir indiquer sur chaque fiche si le jeune est sélectionné ou non.

Si le jeune est sélectionné :
- Déplacer la carte dans l’étape **Sélectionné**.
- Envoyer un courriel bilingue annonçant que le jeune a été retenu.
- Déclencher la facturation pour la saison.

Si le jeune n’est pas sélectionné :
- Déplacer la carte dans l’étape **Non sélectionné**.
- Envoyer un courriel bilingue annonçant le résultat de façon professionnelle et respectueuse.

---

## 9. Facturation pour les joueurs sélectionnés

Pour les jeunes sélectionnés dans l’équipe, il faut gérer la facturation de la saison.

Selon ce qu’Odoo permet le mieux, proposer la meilleure approche entre :

Option A :
- Une seule facture avec trois paiements planifiés.

Option B :
- Trois factures distinctes avec les échéances suivantes :
  - 1er octobre
  - 1er janvier
  - 1er avril

Claude doit analyser quelle option est la plus propre dans Odoo et proposer la meilleure solution.

---

## 10. Données de test

Une fois le processus configuré, créer plusieurs données de test à tous les niveaux :

- Plusieurs sports.
- Plusieurs écoles.
- Plusieurs plages horaires.
- Plusieurs jeunes inscrits.
- Plusieurs parents.
- Des demandes à différentes étapes du pipeline.
- Des cas avec paiement effectué.
- Des cas avec paiement non effectué.
- Des cas sélectionnés.
- Des cas non sélectionnés.
- Des courriels de test.
- Des factures de test.
- Des échéanciers de paiement de test.

Toutes les données doivent être réalistes afin de bien tester le processus complet.

---

## 11. Règle critique pour les courriels

Pendant toute la période de test, peu importe l’adresse courriel du parent ou du contact dans Odoo, tous les courriels doivent obligatoirement être redirigés vers :

aguay@decizif.com

Il ne doit y avoir aucun envoi vers de vrais clients ou parents pendant les tests.

Cette règle doit être appliquée à tous les templates, automatisations, factures, rappels et résultats.

---

## Résultat attendu

Je veux que tu me proposes une solution complète dans Odoo incluant :

- Les modèles nécessaires.
- Les champs à créer.
- Les étapes du CRM.
- Les automatisations.
- Les templates de courriels bilingues.
- La logique de facturation.
- La logique de rappel.
- La logique des résultats après évaluation.
- Les données de test à créer.
- Les précautions nécessaires pour empêcher l’envoi de courriels aux vrais clients pendant la période de test.

Donne-moi une solution claire, structurée et directement applicable dans Odoo.