# Escadron Odoo — Présentation exécutive

> Système intégré de gestion des inscriptions, évaluations, sélections et facturation pour Escadron Sport-Études — saison 2026-2027.

**Version** : Phase 6 (mai 2026) — pipeline complet du formulaire web jusqu'au paiement échelonné de la saison.

---

## 1. Vue d'ensemble

Escadron utilise **Odoo SaaS Enterprise 19.2** (`escadron.odoo.com`) comme plateforme tout-en-un pour gérer le cycle de vie complet d'un candidat athlète :

```
Inscription web → Qualification → Paiement éval → Évaluation physique
       ↓
Sélection (ou liste d'attente, ou refus) → Facturation saison → Suivi paiements
```

### Chiffres clés (état actuel)

| Métrique | Valeur |
|----------|--------|
| Sports couverts | 4 (Baseball, Basketball, Hockey, Volleyball) |
| Écoles partenaires | 11 (Laval + Rive-Nord) |
| Plages d'évaluation 2026-2027 | 44 (juillet — 1 par sport × école) |
| Coachs/assistants enregistrés | 9 |
| Stages CRM | 5 (Demande reçue → Sélectionné/Liste attente/Non sélectionné) |
| Templates email/SMS | 18 emails (FR+EN) + 9 SMS + 2 waitlist (FR+EN) = 29 |
| Utilisateurs portail créés | 37 (29 parents + 8 coachs) |
| Pages portail custom | 3 (`/inscription`, `/mon-espace`, `/espace-coach`) |

### Bénéfices macros pour l'association

| Tâche | Avant Escadron Odoo | Avec Escadron Odoo |
|-------|---------------------|--------------------|
| Recevoir une inscription | Email/papier, ressaisie manuelle | Form web 24/7, données auto-structurées |
| Facturer 50$ éval | Excel manuel | Auto-générée + envoyée par courriel/SMS |
| Suivi paiement | Vérification comptable manuelle | Auto-détection + 4 rappels échelonnés |
| Coordination coachs | Téléphone/email | Portail dédié + impressions à la demande |
| Communication parents | Emails individuels | 11 templates bilingues + SMS optionnel |
| Liste d'attente | Excel ad-hoc, ordre flou | Kanban + auto-promotion FIFO |
| Comptes à recevoir | Aucune visibilité | Écran dédié filtrable par retard |
| Sécurité enfant | Aucune info médicale au coach | Bloc rouge sur fiche d'éval avec allergies/urgence |

---

## 2. Diagramme de flow global

```mermaid
sequenceDiagram
    participant V as Visiteur
    participant F as Form web
    participant O as Odoo CRM
    participant P as Parent (portail)
    participant C as Coach
    participant S as Staff

    V->>F: Soumet inscription (athlète + parents + médical + consentements)
    F->>O: Crée request + lead + partners + 3 vœux école
    O->>P: T1 confirmation (email ou SMS)
    Note over P: Lien "Modifier ma demande" inclus

    S->>O: Bouton "Approuver"
    O->>O: Crée facture éval 50$
    O->>P: T2 + facture + invitation portail
    Note over P: User portail créé auto

    P->>O: Téléverse 4 documents (acte naissance, médical, photo, RAMQ)
    P->>O: Paiement facture 50$
    O->>P: T3 (paiement reçu + détails plage)

    O->>P: T4 rappel D-2 (email + SMS si pref)

    C->>O: Imprime liste de présence + fiches d'éval (PDF)
    Note over C: Code-barre Code128 par athlète

    S->>O: Validation documents (bouton)
    S->>O: Bouton "Sélectionné" / "Liste attente" / "Non sélectionné"

    alt Sélectionné
        O->>O: Crée facture saison 1500$ (3 versements)
        O->>P: T5 (annonce) + T7 (facture)
    else Liste d'attente
        O->>P: T_waitlist (avec position FIFO)
        Note over O: Auto-promotion si désistement
    else Non sélectionné
        O->>P: T6 (refus respectueux)
    end

    loop Toutes les échéances saison
        O->>P: T8a J-10 (rappel courtois)
        O->>P: T8b post-due tous 10j (max 3, ton ferme)
    end
    O->>S: Activity "Appeler le parent" si 3 rappels sans paiement
```

---

## 3. Le processus en 5 étapes

### Étape 1 — Inscription web

**Acteur** : parent (visiteur public)
**URL** : https://escadron.odoo.com/inscription

**Ce qui se passe** :
1. Le parent remplit un formulaire structuré en 8 sections :
   - 1. Joueur (nom, date naissance, sexe, langues, sport, position, contact, mode comm)
   - 2. Sport (équipe actuelle, catégorie, classe)
   - 3. Adresse (avec masques code postal/téléphone)
   - 4. **Santé & urgence** *(NOUVEAU)* — allergies, conditions, médicaments, RAMQ, médecin, contact d'urgence
   - 5. Parent 1 (responsable facturation)
   - 6. Parent 2 (optionnel)
   - 7. Vœux d'école (3 choix avec exclusion en cascade)
   - 8. **Consentements** *(NOUVEAU — 3 distincts)* : CGV obligatoire + Décharge responsabilité obligatoire + Photo/vidéo optionnel
2. À la soumission :
   - Création de `x_escadron_inscription_request`
   - Création des `res.partner` parents + athlète (athlète top-level, parents en `child_ids`)
   - Création de `x_escadron_athlete` (profil sportif)
   - Création des 3 `x_escadron_school_choice` (vœux ordonnés)
   - Création du `crm.lead` au stage "Demande reçue"
   - **T1 confirmation** envoyé immédiatement avec lien sécurisé "Modifier ma demande"

**Bénéfices** :
- Disponible 24/7 sans intervention
- Données structurées prêtes pour les rapports
- Validation côté client (champs requis, formats)
- **Loi 25-conforme** (consentements explicites)
- Lien de correction dans T1 si typo

---

### Étape 2 — Qualification + facturation évaluation

**Acteur** : staff Escadron (interne)
**URL** : Backend Odoo > Escadron > Tableau de bord

**Ce qui se passe** :
1. Le staff voit la nouvelle demande dans la colonne "Demande reçue" du kanban
2. Sur la fiche, l'onglet "Inscription Escadron" affiche tout :
   - Athlète (nom, naissance, sport, position)
   - Parents (avec téléphones)
   - École validée (sélectionnable parmi les 3 vœux)
   - Plage d'évaluation (assignable parmi les 44 disponibles)
3. Bouton **"Approuver la demande"** :
   - Crée `account.move` (facture 50$, product `EVAL-ESCADRON-2026`)
   - Stage → "Approuvée — en attente paiement"
   - Envoie **T2** (email ou SMS selon préférence) avec invoice URL
   - **Crée auto le compte portail parent** + envoi invitation Odoo standard (set-password link)
4. Si la demande est invalide : bouton **"Refuser la candidature"** (envoie T6 avec motif générique)

**Bénéfices** :
- Workflow standardisé (pas de "qui s'occupe de quoi")
- Facturation automatique 0 erreur
- Onboarding portail automatique
- Trace complète dans le chatter du lead

---

### Étape 3 — Évaluation physique

**Acteurs** : coach (terrain) + parent (portail)
**URLs** : https://escadron.odoo.com/espace-coach + impressions PDF

**Ce qui se passe** :
1. **48h avant l'éval** : cron quotidien envoie **T4 rappel** au parent (date, heure, adresse, instructions)
2. Le coach prépare l'évaluation depuis son portail :
   - Voit toutes les plages où il est head/asst1/asst2 (filtre auto via `x_escadron_team_season`)
   - Imprime la **Liste de présence** (1 page, 1 athlète/ligne, code-barre Code128)
   - Imprime les **Fiches d'évaluation** (1 page/athlète, critères sport-spécifiques, mental, physique)
3. **Bloc rouge "INFORMATION MÉDICALE"** *(NOUVEAU)* sur chaque fiche d'éval — visible immédiatement par le coach (allergies, conditions, médicaments, contact d'urgence)
4. Pendant l'éval : coach coche présence + remplit fiche papier
5. Post-éval : codes ATH-2026-NNNN scannables pour ressaisie rapide future

**Bénéfices** :
- Aucun déplacement nécessaire pour récupérer les listes
- **Sécurité enfant** : info médicale en main du coach
- Code-barre permet futur app de saisie digitale
- Liste de présence + fiches dans le bon ordre d'arrivée

---

### Étape 4 — Sélection / Liste d'attente / Refus

**Acteur** : staff (post-éval, après concertation avec coachs)

**3 options visibles dans la fiche du lead au stage "Payée — en attente sélection"** :

| Bouton | Effet | Email envoyé |
|--------|-------|--------------|
| ✓ Documents validés | Set `x_documents_validated = True` (prérequis sélection) | (aucun) |
| **Marquer Sélectionné(e)** | Stage → Sélectionné(40), crée facture saison 1500$ (3 versements), assigne école finale | T5 + T7 |
| **Mettre en liste d'attente** *(NOUVEAU)* | Stage → Liste d'attente(45), assigne position FIFO par sport+école | T_waitlist |
| **Marquer Non sélectionné(e)** | Stage → Non sélectionné(50), template respectueux | T6 |

**Auto-promotion FIFO** *(NOUVEAU)* :
- Si un Sélectionné(40) est repassé en Non sélectionné(50) (= désistement), `base.automation #10` se déclenche
- Trouve le **1er candidat de la liste d'attente** avec mêmes sport+école (par `x_waitlist_position` ASC)
- Le promeut automatiquement (déclenche SA #1055) → facture saison + T5 + T7
- Trace dans le chatter des deux leads

**Bénéfices** :
- Équité totale (FIFO documenté)
- Aucune intervention manuelle si désistement
- Pas de risque "j'ai oublié de promouvoir le suivant"
- Flag `x_promoted_from_waitlist` empêche les boucles infinies

---

### Étape 5 — Facturation saison + suivi paiements

**Acteurs** : système (cron) + staff (escalade) + parent (portail)

**Facture saison 1500$** :
- Émise automatiquement à la sélection
- 3 échéances configurées via `account.payment.term` (33.34% / 33.33% / 33.33% à +90j / +195j / +285j)
- Visible dans le portail parent avec bouton "Payer" pour chaque versement

**Cron quotidien T8** :
- Pour chaque ligne d'échéance non payée :
  - **J-10 → T8a** (ton courtois, "votre versement arrive bientôt")
  - **Post-échéance, tous les 10j → T8b** (ton ferme avec mention "RAPPEL N/3")
  - Après 3 rappels sans paiement → création `mail.activity` "Appeler le parent" (deadline +2j) assignée au commercial du lead

**Écran "Comptes à recevoir Escadron"** (Escadron > Rapports > Comptes à recevoir) :
- Liste des factures `out_invoice` Escadron impayées (eval + saison)
- Filtres : En retard, Non payée, Partiellement payée, Saison, Évaluation
- Tri par date d'échéance
- Vue d'ensemble pour la trésorerie

**Bénéfices** :
- Suivi proactif sans intervention humaine
- Escalade contrôlée (3 rappels avant intervention staff)
- Aucune facture "oubliée" — toutes visibles dans l'écran AR
- Idempotence : pas de double envoi le même jour

---

## 4. Pipeline CRM (state diagram)

```mermaid
stateDiagram-v2
    [*] --> Demande_recue
    Demande_recue --> Approuvee_attente_paiement: Approuver
    Demande_recue --> Non_selectionne: Refuser
    Approuvee_attente_paiement --> Payee_attente_selection: Paiement reçu (auto)
    Approuvee_attente_paiement --> Non_selectionne: Refuser
    Payee_attente_selection --> Selectionne: Marquer Sélectionné
    Payee_attente_selection --> Liste_attente: Mettre en liste d'attente
    Payee_attente_selection --> Non_selectionne: Marquer Non sélectionné
    Liste_attente --> Selectionne: Auto-promotion FIFO si désistement
    Selectionne --> Non_selectionne: Désistement → trigger auto-promotion
    Non_selectionne --> [*]
```

---

## 5. Modèle de données (simplifié)

```mermaid
erDiagram
    res_partner ||--o{ x_escadron_athlete : "main_parent"
    x_escadron_athlete ||--o{ x_escadron_school_choice : "vœux"
    x_escadron_school ||--o{ x_escadron_school_choice : "demandée"
    x_escadron_athlete ||--|| crm_lead : "sport_profile"
    crm_lead ||--o| account_move : "facture_eval_50"
    crm_lead ||--o| account_move : "facture_saison_1500"
    x_escadron_evaluation_slot ||--o{ crm_lead : "slot_eval"
    x_escadron_team_season ||--|| res_partner : "head_coach"
    x_escadron_evaluation_slot ||--o{ x_escadron_team_season : "via school+sport"
```

**8 modèles custom Escadron** :
- `x_escadron_sport` (4 records) — Baseball, Basketball, Hockey, Volleyball
- `x_escadron_school` (11) — écoles partenaires
- `x_escadron_school_choice` — vœux athlète↔école avec ordre
- `x_escadron_athlete` — profil sportif (~25 champs incluant médical + documents)
- `x_escadron_inscription_request` — capture form web
- `x_escadron_evaluation_slot` (44) — créneaux d'évaluation 2h
- `x_escadron_team_season` (14) — coachs assignés par école×sport×saison
- `x_escadron_season` — saisons sportives

---

## 6. Inventaire des écrans

### Pour le PARENT
| URL | Description |
|-----|-------------|
| `/inscription` | Formulaire d'inscription public 24/7 |
| `/inscription/modifier?req=X&token=Y` | Édition de la demande après soumission |
| `/web/login` | Connexion portail |
| `/my` | Dashboard standard Odoo + carte Escadron |
| `/mon-espace` | Vue d'ensemble : athlètes, statut, plages, factures, documents |
| `/my/invoices` | Toutes les factures + paiement en ligne |

### Pour le COACH
| URL | Description |
|-----|-------------|
| `/web/login` | Connexion portail |
| `/espace-coach` | Plages assignées + listes d'athlètes + boutons impression |
| `/report/pdf/escadron.report_attendance_doc/<slot_id>` | PDF Liste de présence |
| `/report/pdf/escadron.report_evaluation_doc/<slot_id>` | PDF Fiches d'évaluation (1 par athlète) |

### Pour le STAFF (interne Odoo)
| Menu | Action |
|------|--------|
| Escadron > Tableau de bord | Kanban CRM 5 colonnes + filtres sport |
| Escadron > Demandes | Liste des `x_escadron_inscription_request` |
| Escadron > Athlètes | Profils sportifs |
| Escadron > Plages d'évaluation | Liste/calendrier des 44 créneaux |
| Escadron > Coachs | Filtre `x_is_coach=True` |
| Escadron > Rapports > Liste de présence | Impression PDF |
| Escadron > Rapports > Fiches d'évaluation | Impression PDF |
| Escadron > Rapports > **Comptes à recevoir** | Suivi factures impayées |
| Escadron > Gestion > Saisons / Sports / Écoles / Équipes | Configuration |

---

## 7. Communications automatisées (29 templates)

| Code | Quand | Email | SMS | Destinataire |
|------|-------|-------|-----|--------------|
| T1 | Form soumis | ✓ FR+EN | ✓ FR | Parent (+ jeune si pref SMS) |
| T2 | Approuver | ✓ FR+EN | ✓ FR | Parent |
| T3 | Paiement éval reçu | ✓ FR+EN | ✓ FR | Parent |
| T4 | Rappel D-2 éval | ✓ FR+EN | ✓ FR | Parent + jeune |
| T5 | Sélectionné | ✓ FR+EN | ✓ FR | Parent + jeune |
| T6 | Non sélectionné | ✓ FR+EN | ✓ FR | Parent |
| T7 | Facture saison | ✓ FR+EN | ✓ FR | Parent |
| T8a | Rappel J-10 versement | ✓ FR+EN | ✓ FR | Parent |
| T8b | Rappel post-due (×3) | ✓ FR+EN | ✓ FR | Parent |
| T9 | Reçu paiement saison | ✓ FR+EN | (email seul) | Parent |
| T_waitlist | Liste d'attente | ✓ FR+EN | (email seul) | Parent |

**Filtres redirection test** :
- Tous les emails → interceptés vers `aguay@decizif.com` (config `escadron.test_redirect_email`)
- Tous les SMS → réécrits vers numéro test (config `escadron.test_sms_redirect_number`)
- Désactivable via `"DISABLED"` avant prod

---

## 8. Roadmap

### ✅ Livré (Phases 1 à 6 — avril-mai 2026)

- Phase 1 : Site web Escadron clone (8 pages + 11 articles blog)
- Phase 2 : Pipeline CRM complet + 18 templates email + facturation 50$/1500$
- Phase 3 : Portails parent + coach + auto-onboarding
- Phase 4 : Cron rappels facture saison T8a/T8b + escalade
- Phase 5 : Routage SMS + consentement explicite
- Phase 6 : Médical/urgence + 3 consentements séparés + upload documents + lien modify + liste d'attente avec auto-promotion FIFO

### 🔄 En cours / À configurer

| Item | Action attendue |
|------|-----------------|
| Provider SMS (Odoo IAP) | Acheter crédits dans Settings > Technical > IAP |
| Langue `en_US` | Activer dans Settings > Translations + repointer 11 templates EN |
| SMTP outbound | Configurer serveur de courriel sortant |
| DNS SPF/DKIM | Configurer pour `noreply@escadron.com` |
| Désactiver redirections test | `escadron.test_redirect_email = "DISABLED"` + `escadron.test_sms_redirect_number = "DISABLED"` |

### 📅 Évolutions futures (non livrées)

- Dashboard analytics (taux conversion, délais moyens, NPS)
- Multi-sport pour 1 jeune (Hockey + Basketball avec 1 inscription)
- Auto-renewal saison suivante (invitation pré-remplie aux Sélectionnés)
- Intégration #fédération (Hockey Quebec, Baseball QC)
- Saisie digitale des évaluations (app mobile coach scan code-barre)
- Survey post-éval (NPS parents)
- Politique de remboursement automatisée

---

## 9. Sécurité & conformité

| Aspect | Implémentation |
|--------|----------------|
| Authentification | Odoo standard + portail (group_portal) |
| Mot de passe | Email d'invitation avec lien set-password (auth_signup) |
| ACL portails | Record rules : un parent ne voit QUE ses athlètes (filtre `x_main_parent_id = user.partner_id.id`) |
| Sensibilité médical | Lecture limitée au coach assigné + staff |
| **Loi 25 (Québec)** | Consentements distincts CGV / Décharge / Photo-vidéo |
| Anti-pourriel CASL | Consentement SMS explicite + mention STOP |
| Tokens modify | Format ID-DateTime-Microseconds (~30 chars, hard-to-guess) |
| Redirection test | TOUS les emails/SMS interceptés tant que prod pas activée |

---

## 10. Annexe technique

### Versions
- **Odoo** : SaaS 19.2 Enterprise (`saas~19.2+e`)
- **Database** : `escadron`
- **Instance** : https://escadron.odoo.com
- **Repo code** : https://github.com/denisstgermain/escadron (cette page)
- **Repo implémentation** : `D:\GithubRepo\escadron-clone\` (90+ scripts Python XML-RPC)

### Contraintes Odoo SaaS découvertes (47+ documentées)

- Pas de modules custom Python — tout via XML-RPC
- `import` interdit dans server actions safe_eval (sauf `datetime` pré-injecté)
- `t-esc` silencieusement ignoré → utiliser `t-out` (Odoo 19.2)
- `request`/`user`/`env` pas en scope dans `website.page` QWeb → utiliser `website.env.user`
- `res.users.groups_id` renommé en `group_ids`
- `res.partner.mobile` n'existe pas — utiliser `phone` avec concat
- `crm.stage.team_id` n'existe pas
- Search views très strictes — éviter `<separator/>` inutile

### Statistiques code

- **~90 scripts Python** (numérotés 01-92) couvrant 6 phases
- **~30 vues custom** (forms + pages portail + reports + inheritance)
- **18 server actions** + **10 base.automation** + **2 cron**
- **~80 champs custom** sur 11 modèles
- **0 module Python custom** (contrainte SaaS)

### Crédits

Système conçu et implémenté pour Escadron Sport-Études — saison 2026-2027.
Architecture, développement et documentation : Denis St-Germain (Decizif) avec assistance Claude Code (Anthropic).

---

*Dernière mise à jour : 2026-05-02 — Phase 6 livrée*
