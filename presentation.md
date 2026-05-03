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



## 8. 👥 Détail des portails

Le système Escadron offre **deux portails distincts** accessibles via courriel et mot de passe : un pour les parents (visualisation et gestion de leur dossier), un pour les coachs (préparation des évaluations). Voici en détail ce que chacun voit.

> 🔐 **Comment se connecter** : rendez-vous sur [escadron.odoo.com/web/login](https://escadron.odoo.com/web/login). Le compte est créé **automatiquement** lorsque le staff approuve une demande (parent) ou lorsqu'un coach est ajouté à une équipe. Un courriel d'invitation est envoyé avec un lien pour définir le mot de passe. Pour obtenir un compte de démonstration, contactez l'administrateur Escadron.

<style>
/* Portal mockup boxes */
.portal-grid { display: grid; grid-template-columns: 1fr; gap: 24px; margin-top: 20px; }
.portal-box { background: #fff; border: 1px solid #e5e7eb; border-radius: 8px; overflow: hidden; box-shadow: 0 1px 3px rgba(0,0,0,0.06); }
.portal-box-header { background: linear-gradient(135deg, #0c477f, #063459); color: #fff; padding: 16px 20px; }
.portal-box-icon { font-size: 28px; vertical-align: middle; margin-right: 8px; }
.portal-box-title { font-size: 18px; font-weight: bold; display: inline-block; vertical-align: middle; }
.portal-box-url { display: block; font-size: 13px; opacity: 0.9; margin-top: 4px; font-family: monospace; }
.portal-box-caption { display: block; font-size: 11px; opacity: 0.8; margin-top: 6px; }
.portal-box-content { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; padding: 20px; }
@media (max-width: 768px) { .portal-box-content { grid-template-columns: 1fr; } }
.portal-mockup { background: #f3f4f6; border: 1px solid #e5e7eb; border-radius: 4px; padding: 12px; font-size: 11px; }
.portal-mockup-header { color: #0c477f; font-weight: bold; font-size: 13px; margin-bottom: 8px; }
.portal-mockup-card { background: #fff; border: 1px solid #d1d5db; border-radius: 4px; padding: 8px; margin-bottom: 6px; }
.portal-mockup-card-title { color: #0c477f; font-weight: bold; font-size: 11px; }
.portal-mockup-meta { color: #6b7280; font-size: 10px; margin-top: 2px; }
.portal-mockup-badge { background: #d1ecf1; color: #0c5460; padding: 2px 6px; border-radius: 4px; font-size: 9px; font-weight: bold; display: inline-block; }
.portal-mockup-timeline { display: flex; align-items: center; gap: 4px; margin: 6px 0; font-size: 9px; color: #6b7280; }
.portal-mockup-dot { width: 8px; height: 8px; border-radius: 50%; background: #0f5132; display: inline-block; }
.portal-mockup-row { display: flex; justify-content: space-between; padding: 4px 0; border-bottom: 1px dashed #e5e7eb; font-size: 10px; }
.portal-mockup-btn { background: #0c477f; color: #fff; padding: 3px 10px; border-radius: 3px; font-size: 10px; display: inline-block; }
.portal-functions { border: 1px solid #e5e7eb; border-radius: 4px; padding: 0; font-size: 12px; }
.portal-functions h4 { color: #0c477f; margin: 0; padding: 10px 14px; background: #f9fafb; border-bottom: 1px solid #e5e7eb; font-size: 13px; }
.portal-functions table { width: 100%; border-collapse: collapse; }
.portal-functions td { padding: 6px 14px; border-bottom: 1px solid #f0f0f0; font-size: 11px; vertical-align: top; }
.portal-functions td:first-child { width: 35%; font-weight: bold; color: #0c477f; }
.portal-login-banner { background: #fff8e1; border: 1px solid #ffe082; border-radius: 6px; padding: 14px 20px; margin: 20px 0; font-size: 13px; }
.portal-login-banner b { color: #856404; }
</style>



<div class="portal-grid">

<!-- Box 1 — Portail parent -->
<div class="portal-box">
<div class="portal-box-header">
<span class="portal-box-icon">🏠</span>
<span class="portal-box-title">Portail parent</span>
<span class="portal-box-url">https://escadron.odoo.com/mon-espace</span>
<span class="portal-box-caption">Accessible aux parents avec compte portail (créé auto à l'approbation de la demande)</span>
</div>
<div class="portal-box-content">

<div class="portal-mockup">
<div class="portal-mockup-header">Bonjour Sophie Bélanger</div>
<div style="font-size:10px;color:#6b7280;margin-bottom:8px;">Voici les informations de vos athlètes inscrits chez Escadron.</div>
<div class="portal-mockup-card">
<div><span class="portal-mockup-card-title">Alex Bélanger</span> <span class="portal-mockup-badge" style="background:#0c477f;color:#fff;font-family:monospace;margin-left:6px;">ATH-2026-0010</span></div>
<div class="portal-mockup-meta"><b>Sport:</b> Hockey | <b>École:</b> Collège Letendre | <b>Né(e):</b> 2010-08-12</div>
<div style="margin:6px 0;"><span class="portal-mockup-badge" style="background:#d1e7dd;color:#0f5132;">SÉLECTIONNÉ(E)</span></div>
<div class="portal-mockup-timeline">
<span class="portal-mockup-dot"></span>Inscrite → <span class="portal-mockup-dot"></span>Validée → <span class="portal-mockup-dot"></span>Payée → <span class="portal-mockup-dot"></span>Sélectionné(e)
</div>
<div style="border-top:1px dashed #ddd;padding-top:6px;margin-top:6px;">
<div style="font-weight:bold;font-size:10px;color:#0c477f;">📅 PLAGE D'ÉVALUATION</div>
<div style="font-size:10px;">Sam 18 juillet 2026, 11h00 → 13h00<br/>Collège Letendre, 1000 boul. Letendre, Laval</div>
</div>
<div style="border-top:1px dashed #ddd;padding-top:6px;margin-top:6px;">
<div style="font-weight:bold;font-size:10px;color:#0c477f;">💰 FACTURES</div>
<div class="portal-mockup-row"><span>INV/2026/00005 — Éval 50$<br/><span style="font-size:9px;color:#0f5132;">✓ Payée</span></span><span class="portal-mockup-btn">Voir</span></div>
<div class="portal-mockup-row" style="border:0;"><span>INV/2026/00006 — Saison 1500$<br/><span style="font-size:9px;color:#856404;">⏳ À payer</span></span><span class="portal-mockup-btn" style="background:#10b981;">Payer</span></div>
</div>
<div style="border-top:1px dashed #ddd;padding-top:6px;margin-top:6px;">
<div style="font-weight:bold;font-size:10px;color:#0c477f;">📎 DOCUMENTS</div>
<div class="portal-mockup-row"><span>Acte de naissance <span style="color:#0f5132;">✓</span></span><span class="portal-mockup-btn">Remplacer</span></div>
<div class="portal-mockup-row" style="border:0;"><span>Certificat médical <span style="color:#856404;">⏳</span></span><span class="portal-mockup-btn">Téléverser</span></div>
</div>
</div>
</div>

<div class="portal-functions">
<h4>📋 Fonctions disponibles</h4>
<table>
<tr><td>En-tête personnalisé</td><td>« Bonjour [nom du parent] »</td></tr>
<tr><td>Liste athlètes liés</td><td>Une carte par enfant (parent 1 OU parent 2)</td></tr>
<tr><td>Code athlète unique</td><td>Badge ATH-2026-NNNN scannable</td></tr>
<tr><td>Métadonnées</td><td>Sport, école validée, date de naissance</td></tr>
<tr><td>Statut courant</td><td>Badge coloré (5 stages)</td></tr>
<tr><td>Timeline visuelle</td><td>4 étapes : Inscrite → Validée → Payée → Résultat</td></tr>
<tr><td>Plage d'évaluation</td><td>Date, heure, école, adresse</td></tr>
<tr><td>Factures liées</td><td>Liste avec montant, statut, bouton « Payer »</td></tr>
<tr><td>📎 Documents (4)</td><td>Acte naissance, certif médical, photo, carte santé — Téléverser/Remplacer</td></tr>
<tr><td>Messages contextuels</td><td>Encart jaune si stage 1, encart rouge si non sélectionné</td></tr>
<tr><td>Liens portail</td><td>Toutes mes factures, Mot de passe, Déconnexion</td></tr>
</table>
</div>

</div>
</div>

<!-- Box 2 — Portail coach -->
<div class="portal-box">
<div class="portal-box-header">
<span class="portal-box-icon">👨‍🏫</span>
<span class="portal-box-title">Portail coach</span>
<span class="portal-box-url">https://escadron.odoo.com/espace-coach</span>
<span class="portal-box-caption">Accessible aux coachs (head + assistants) avec compte portail (créé auto à l'ajout dans une équipe)</span>
</div>
<div class="portal-box-content">

<div class="portal-mockup">
<div class="portal-mockup-header">Espace Coach</div>
<div style="font-size:10px;color:#6b7280;margin-bottom:8px;">Bonjour <b>Marc Lapointe</b>. <b>3</b> plage(s) assignée(s) sur <b>1</b> équipe.</div>
<div class="portal-mockup-card">
<div class="portal-mockup-card-title">Hockey @ Collège Letendre</div>
<div class="portal-mockup-meta">📅 Sam 18 juillet 2026, 15h00 → 17h00</div>
<div class="portal-mockup-meta">📍 1000 boul. Letendre, Laval</div>
<div style="margin:6px 0;"><span class="portal-mockup-badge" style="background:#f0f7ff;color:#0c477f;">5 athlètes</span> <span class="portal-mockup-badge" style="background:#f0f7ff;color:#0c477f;margin-left:4px;">Capacité : 6</span></div>
<table style="width:100%;border-collapse:collapse;font-size:10px;margin-top:6px;">
<tr style="background:#0c477f;color:#fff;">
<th style="padding:3px;text-align:left;">#</th><th style="padding:3px;text-align:left;">Code</th><th style="padding:3px;text-align:left;">Nom</th><th style="padding:3px;text-align:left;">Naiss.</th>
</tr>
<tr><td style="padding:3px;">1</td><td style="padding:3px;font-family:monospace;">ATH-2026-0010</td><td style="padding:3px;"><b>Alex Bélanger</b></td><td style="padding:3px;">2010-08-12</td></tr>
<tr><td style="padding:3px;">2</td><td style="padding:3px;font-family:monospace;">ATH-2026-0015</td><td style="padding:3px;"><b>Léa Côté</b></td><td style="padding:3px;">2012-06-09</td></tr>
<tr><td style="padding:3px;color:#888;" colspan="4">... 3 autres athlètes</td></tr>
</table>
<div style="margin-top:8px;">
<span class="portal-mockup-btn" style="background:#0c477f;">📄 Liste de présence</span>
<span class="portal-mockup-btn" style="background:#fff;color:#0c477f;border:1px solid #0c477f;margin-left:4px;">📋 Fiches d'évaluation</span>
</div>
</div>
</div>

<div class="portal-functions">
<h4>📋 Fonctions disponibles</h4>
<table>
<tr><td>En-tête personnalisé</td><td>« Bonjour [nom du coach] »</td></tr>
<tr><td>Compteur résumé</td><td>Nb plages assignées + nb équipes</td></tr>
<tr><td>Liste plages assignées</td><td>Toutes plages où coach = head OU asst1 OU asst2</td></tr>
<tr><td>Détails par plage</td><td>Sport, école, date/heure, adresse, capacité</td></tr>
<tr><td>Tableau athlètes</td><td>Code, nom, naissance, position, parent</td></tr>
<tr><td>📄 Liste de présence (PDF)</td><td>1 page/plage avec code-barre Code128</td></tr>
<tr><td>📋 Fiches d'évaluation (PDF)</td><td>1 page/athlète + bloc rouge INFO MÉDICALE</td></tr>
<tr><td>Liens portail</td><td>Mot de passe, Déconnexion</td></tr>
<tr><td>Sécurité</td><td>Coach voit UNIQUEMENT ses propres plages (record rule)</td></tr>
</table>
</div>

</div>
</div>

</div>

> **Note de sécurité** : chaque utilisateur portail ne voit QUE ses propres données (filtre sur `x_main_parent_id`/`x_parent2_id` pour parent ; `x_escadron_team_season` pour coach). Mots de passe gérés par Odoo standard, jamais stockés en clair.

## 9. 📧 Exemples de communications

Voici un aperçu visuel de chaque communication automatisée envoyée par le système. Toutes existent aussi en version EN (à activer dans Odoo).

<style>
/* Email + Invoice example boxes */
.email-grid, .invoice-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(420px, 1fr));
  gap: 20px;
  margin-top: 20px;
}
.email-box, .invoice-box {
  background: #fff;
  border: 1px solid #e5e7eb;
  border-radius: 6px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(0,0,0,0.06);
  display: flex;
  flex-direction: column;
}
.email-box-header, .invoice-box-header {
  background: #f9fafb;
  padding: 10px 14px;
  border-bottom: 1px solid #e5e7eb;
  display: flex;
  align-items: flex-start;
  gap: 10px;
}
.email-badge {
  background: #0c477f;
  color: #fff;
  font-size: 11px;
  padding: 4px 8px;
  border-radius: 4px;
  flex-shrink: 0;
}
.email-box-title { flex: 1; }
.email-box-name, .invoice-box-title {
  color: #0c477f;
  font-weight: bold;
  font-size: 15px;
}
.email-box-when, .invoice-box-when {
  color: #6b7280;
  font-size: 11px;
  margin-top: 3px;
}
.email-box-subject {
  color: #374151;
  font-size: 11px;
  margin-top: 4px;
}
.email-box-body, .invoice-box-body {
  padding: 0;
  max-height: 380px;
  overflow-y: auto;
  font-size: 12px;
}
.email-box-body > div { margin: 0; }

/* Invoice document mock */
.inv-doc {
  padding: 14px;
  font-family: sans-serif;
  font-size: 11px;
  color: #222;
}
.inv-doc-header {
  display: flex;
  justify-content: space-between;
  border-bottom: 2px solid #0c477f;
  padding-bottom: 8px;
  margin-bottom: 12px;
}
.inv-doc-logo {
  color: #0c477f;
  font-weight: bold;
  font-size: 22px;
  letter-spacing: 1px;
}
.inv-doc-num {
  text-align: right;
  font-size: 11px;
}
.inv-doc-bill {
  background: #f9fafb;
  padding: 8px;
  border-radius: 4px;
  margin-bottom: 10px;
}
.inv-doc-lines {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 10px;
}
.inv-doc-lines th {
  background: #0c477f;
  color: #fff;
  padding: 6px;
  font-size: 10px;
  text-align: left;
}
.inv-doc-lines td {
  padding: 8px;
  border-bottom: 1px solid #e5e7eb;
  vertical-align: top;
}
.inv-doc-lines small {
  color: #6b7280;
  font-size: 10px;
}
.inv-doc-totals {
  width: 100%;
  margin-left: auto;
  margin-bottom: 10px;
}
.inv-doc-totals td {
  padding: 4px 8px;
  text-align: right;
  font-size: 11px;
}
.inv-doc-totals td:first-child { color: #6b7280; }
.inv-doc-grand td {
  border-top: 2px solid #0c477f;
  font-size: 13px !important;
  padding-top: 6px !important;
}
.inv-doc-schedule {
  background: #fff8e1;
  padding: 8px;
  border-radius: 4px;
  margin-top: 10px;
  border: 1px solid #ffe082;
}
.inv-doc-schedule-title {
  font-weight: bold;
  font-size: 11px;
  margin-bottom: 6px;
  color: #856404;
}
.inv-doc-schedule-table {
  width: 100%;
  font-size: 10px;
  border-collapse: collapse;
}
.inv-doc-schedule-table th, .inv-doc-schedule-table td {
  padding: 4px;
  border-bottom: 1px solid #ffe082;
}
.inv-doc-pay {
  text-align: center;
  margin-top: 12px;
}
.inv-doc-pay-btn {
  background: #10b981;
  color: #fff;
  padding: 6px 16px;
  border-radius: 4px;
  text-decoration: none;
  font-size: 12px;
  font-weight: bold;
  display: inline-block;
}
</style>

<div class="email-grid">
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T1</b></span>
<div class="email-box-title">
<div class="email-box-name">Confirmation de réception</div>
<div class="email-box-when">📨 Auto à la soumission du form</div>
<div class="email-box-subject">Sujet : <i>Inscription reçue — Escadron</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Inscription reçue</div><div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour,</p>
<p>Nous avons bien reçu la demande d'inscription pour <b>Alex Bélanger</b> en <b>Hockey</b>.</p>
<p>Notre équipe va examiner votre demande et vous reviendra rapidement avec les prochaines étapes.</p>
<p>Merci de votre intérêt pour Escadron !</p>
</div><div style="background:#f4f4f4;padding:12px 24px;font-family:sans-serif;font-size:12px;color:#666;">© Escadron — programme sport-études. Pour toute question : info@escadron.com<p style="margin-top:20px;font-size:13px;color:#666;border-top:1px solid #eee;padding-top:14px;">
<b>Une erreur dans votre demande ?</b><br/>
Vous pouvez la corriger via ce lien sécurisé :<br/>
<a href="https://escadron.odoo.com/inscription/modifier?req=42&amp;token=42-20260502102345-123456" style="color:#0c477f;">Modifier ma demande</a>
</p>
</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T2</b></span>
<div class="email-box-title">
<div class="email-box-name">Demande approuvée</div>
<div class="email-box-when">📨 Staff clique « Approuver »</div>
<div class="email-box-subject">Sujet : <i>Demande validée — facture d'évaluation jointe</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Demande validée — Frais d'évaluation</div><div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour,</p>
<p>Bonne nouvelle ! La demande d'évaluation pour <b>[exemple]</b> a été acceptée.</p>
<p>Veuillez acquitter la facture ci-jointe de <b>[exemple] $</b> afin de confirmer la participation à l'évaluation à <b>Collège Letendre</b>.</p>
<p><a href="[exemple]" style="background:#d3072e;color:#fff;padding:10px 20px;text-decoration:none;display:inline-block;font-weight:bold;">Voir / payer la facture</a></p>
<p>Merci !</p>
</div><div style="background:#f4f4f4;padding:12px 24px;font-family:sans-serif;font-size:12px;color:#666;">© Escadron — programme sport-études. Pour toute question : info@escadron.com</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T3</b></span>
<div class="email-box-title">
<div class="email-box-name">Paiement éval reçu</div>
<div class="email-box-when">📨 Auto au paiement de la facture 50$</div>
<div class="email-box-subject">Sujet : <i>Paiement reçu — Détails de l'évaluation</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Paiement reçu — Convocation à l'évaluation</div><div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour,</p>
<p>Nous confirmons la réception du paiement pour les frais d'évaluation. Voici les détails de l'évaluation :</p>
<ul>
<li><b>Athlète :</b> [exemple]</li>
<li><b>Sport :</b> [exemple]</li>
<li><b>École :</b> Collège Letendre</li>
<li><b>Date / heure :</b> [exemple]</li>
<li><b>Adresse :</b> [exemple]</li>
</ul>
<p><b>Instructions :</b> [exemple]</p>
<p>Bonne chance !</p>
</div><div style="background:#f4f4f4;padding:12px 24px;font-family:sans-serif;font-size:12px;color:#666;">© Escadron — programme sport-études. Pour toute question : info@escadron.com</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T4</b></span>
<div class="email-box-title">
<div class="email-box-name">Rappel D-2 évaluation</div>
<div class="email-box-when">📨 Cron J-2 avant l'évaluation</div>
<div class="email-box-subject">Sujet : <i>Rappel — Évaluation dans 2 jours</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Rappel — Évaluation dans 2 jours</div><div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour,</p>
<p>Petit rappel : l'évaluation de <b>[exemple]</b> aura lieu dans 2 jours.</p>
<ul>
<li><b>Sport :</b> [exemple]</li>
<li><b>École :</b> Collège Letendre</li>
<li><b>Date / heure :</b> [exemple]</li>
<li><b>Adresse :</b> [exemple]</li>
</ul>
<p><b>Important :</b> [exemple]</p>
</div><div style="background:#f4f4f4;padding:12px 24px;font-family:sans-serif;font-size:12px;color:#666;">© Escadron — programme sport-études. Pour toute question : info@escadron.com</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T5</b></span>
<div class="email-box-title">
<div class="email-box-name">Sélectionné(e)</div>
<div class="email-box-when">📨 Staff clique « Marquer Sélectionné »</div>
<div class="email-box-subject">Sujet : <i>Félicitations — vous êtes sélectionné !</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Félicitations — Sélectionné !</div><div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour,</p>
<p>Excellente nouvelle ! <b>[exemple]</b> a été sélectionné pour intégrer l'équipe <b>[exemple]</b> à <b>Collège Letendre</b> pour la saison 2026-2027.</p>
<p>Une facture pour les frais de saison sera émise prochainement avec un paiement en 3 versements.</p>
<p>Bienvenue dans l'équipe Escadron !</p>
</div><div style="background:#f4f4f4;padding:12px 24px;font-family:sans-serif;font-size:12px;color:#666;">© Escadron — programme sport-études. Pour toute question : info@escadron.com</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T6</b></span>
<div class="email-box-title">
<div class="email-box-name">Non sélectionné(e)</div>
<div class="email-box-when">📨 Staff clique « Refuser » ou « Non sélectionné »</div>
<div class="email-box-subject">Sujet : <i>Résultat de l'évaluation Escadron</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Résultat de l'évaluation</div><div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour,</p>
<p>Merci d'avoir participé à l'évaluation Escadron pour <b>[exemple]</b>.</p>
<p>Nous regrettons de vous informer que votre candidature n'a pas été retenue cette année. La compétition était forte et nous saluons l'effort et l'engagement de votre enfant.</p>
<p>Nous vous encourageons à poursuivre la pratique sportive et à postuler à nouveau l'an prochain.</p>
<p>Bonne continuation !</p>
</div><div style="background:#f4f4f4;padding:12px 24px;font-family:sans-serif;font-size:12px;color:#666;">© Escadron — programme sport-études. Pour toute question : info@escadron.com</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T7</b></span>
<div class="email-box-title">
<div class="email-box-name">Facture saison émise</div>
<div class="email-box-when">📨 Auto avec T5 (facture 1500$)</div>
<div class="email-box-subject">Sujet : <i>Facture saison Escadron 2026-2027</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Facture — Saison 2026-2027</div><div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour,</p>
<p>Voici la facture pour la saison <b>2026-2027</b> de <b>[exemple]</b> à <b>Collège Letendre</b>.</p>
<p><b>Montant total :</b> [exemple] $</p>
<p>Le paiement est échelonné en 3 versements (1 octobre, 15 janvier, 15 avril).</p>
<p><a href="[exemple]" style="background:#d3072e;color:#fff;padding:10px 20px;text-decoration:none;display:inline-block;font-weight:bold;">Voir / payer la facture</a></p>
</div><div style="background:#f4f4f4;padding:12px 24px;font-family:sans-serif;font-size:12px;color:#666;">© Escadron — programme sport-études. Pour toute question : info@escadron.com</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T8a</b></span>
<div class="email-box-title">
<div class="email-box-name">Rappel pré-échéance J-10</div>
<div class="email-box-when">📨 Cron 10j avant chaque échéance</div>
<div class="email-box-subject">Sujet : <i>Rappel — Versement saison 2026-2027 dans 10 jours</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Rappel d'échéance — Saison 2026-2027</div>
<div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour <t/>,</p>

<p>Un rappel amical : un versement pour la saison Escadron <b>2026-2027</b> arrive à échéance dans <b>10 jours</b>.</p>

<table style="width:100%;border-collapse:collapse;margin:18px 0;font-size:14px;">
<tr style="background:#f0f7ff;"><td style="padding:10px;border:1px solid #ddd;width:40%;"><b>Athlète</b></td><td style="padding:10px;border:1px solid #ddd;">Alex Bélanger</td></tr>
<tr><td style="padding:10px;border:1px solid #ddd;background:#f0f7ff;"><b>Montant à régler</b></td><td style="padding:10px;border:1px solid #ddd;font-size:18px;color:#0c477f;"><b>574.88 $</b></td></tr>
<tr><td style="padding:10px;border:1px solid #ddd;background:#f0f7ff;"><b>Date d'échéance</b></td><td style="padding:10px;border:1px solid #ddd;"><b>2027-02-09</b></td></tr>
</table>

<p>Vous pouvez consulter et régler la facture depuis votre espace personnel :</p>
<p style="text-align:center;margin:24px 0;"><a href="https://escadron.odoo.com/mon-espace" style="background:#0c477f;color:#fff;padding:12px 24px;border-radius:4px;text-decoration:none;font-weight:bold;">Accéder à mon espace</a></p>

<p style="color:#666;font-size:12px;margin-top:30px;">Merci de votre confiance,<br/>L'équipe Escadron</p>
</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T8b</b></span>
<div class="email-box-title">
<div class="email-box-name">Rappel post-échéance</div>
<div class="email-box-when">📨 Cron tous les 10j après échéance (×3 max)</div>
<div class="email-box-subject">Sujet : <i>RAPPEL 1/3 — Versement saison en retard</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#c2410c;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Versement en retard — Saison 2026-2027 (Rappel 1/3)</div>
<div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour <t/>,</p>

<p>Notre système indique qu'un versement pour la saison Escadron <b>2026-2027</b> n'a pas encore été reçu et est désormais en retard.</p>

<table style="width:100%;border-collapse:collapse;margin:18px 0;font-size:14px;border:2px solid #c2410c;">
<tr style="background:#fff7ed;"><td style="padding:10px;border:1px solid #ddd;width:40%;"><b>Athlète</b></td><td style="padding:10px;border:1px solid #ddd;">Alex Bélanger</td></tr>
<tr><td style="padding:10px;border:1px solid #ddd;background:#fff7ed;"><b>Montant en retard</b></td><td style="padding:10px;border:1px solid #ddd;font-size:18px;color:#c2410c;"><b>574.88 $</b></td></tr>
<tr><td style="padding:10px;border:1px solid #ddd;background:#fff7ed;"><b>Date d'échéance dépassée</b></td><td style="padding:10px;border:1px solid #ddd;color:#c2410c;"><b>2027-02-09</b></td></tr>
<tr><td style="padding:10px;border:1px solid #ddd;background:#fff7ed;"><b>Nombre de jours de retard</b></td><td style="padding:10px;border:1px solid #ddd;"><b>5 jours</b></td></tr>
</table>

<p><b>Merci de régulariser cette situation sans délai.</b> Vous pouvez régler depuis votre espace personnel :</p>
<p style="text-align:center;margin:24px 0;"><a href="https://escadron.odoo.com/mon-espace" style="background:#c2410c;color:#fff;padding:12px 24px;border-radius:4px;text-decoration:none;font-weight:bold;">Régler maintenant</a></p>

<p style="font-size:12px;color:#666;border-top:1px solid #eee;padding-top:12px;margin-top:24px;">
Si vous avez déjà effectué le paiement, veuillez ignorer ce message — il peut s'écouler 1 à 2 jours ouvrables avant que nous le recevions.<br/>
Pour toute question ou difficulté de paiement, contactez-nous : <a href="mailto:info@escadron.com">info@escadron.com</a>
</p>

<p style="color:#666;font-size:12px;margin-top:18px;">L'équipe Escadron</p>
</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T9</b></span>
<div class="email-box-title">
<div class="email-box-name">Reçu paiement saison</div>
<div class="email-box-when">📨 Auto à chaque versement saison reçu</div>
<div class="email-box-subject">Sujet : <i>Paiement saison reçu — Escadron</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Paiement reçu — Saison 2026-2027</div><div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour,</p>
<p>Nous confirmons la réception d'un paiement pour la saison <b>2026-2027</b> de <b>[exemple]</b>.</p>
<p>Merci !</p>
</div><div style="background:#f4f4f4;padding:12px 24px;font-family:sans-serif;font-size:12px;color:#666;">© Escadron — programme sport-études. Pour toute question : info@escadron.com</div>
</div>
</div>
<div class="email-box">
<div class="email-box-header">
<span class="email-badge"><b>T_waitlist</b></span>
<div class="email-box-title">
<div class="email-box-name">Liste d'attente</div>
<div class="email-box-when">📨 Staff clique « Mettre en liste d'attente »</div>
<div class="email-box-subject">Sujet : <i>Liste d'attente — Saison 2026-2027</i></div>
</div>
</div>
<div class="email-box-body">
<div style="background:#0c477f;color:#fff;padding:18px 24px;font-family:sans-serif;font-size:18px;font-weight:bold;">Vous êtes sur la liste d'attente — Saison 2026-2027</div>
<div style="font-family:sans-serif;font-size:14px;color:#333;padding:18px 24px;line-height:1.6;">
<p>Bonjour Sophie Bélanger,</p>

<p>Suite à l'évaluation de <b>Alex Bélanger</b> pour le sport <b>Hockey</b>, nous vous informons que votre candidature a été placée sur la <b>liste d'attente</b> pour la saison 2026-2027.</p>

<p>Cela signifie que votre jeune répond aux critères mais que toutes les places disponibles sont actuellement attribuées. Si une place se libère (désistement, etc.), vous serez automatiquement contacté(e) en suivant l'ordre de priorité.</p>

<table style="width:100%;border-collapse:collapse;margin:18px 0;font-size:13px;">
<tr><td style="border:1px solid #ddd;padding:10px;background:#f0f7ff;width:50%;"><b>Position</b></td><td style="border:1px solid #ddd;padding:10px;"><b>2</b> sur la liste pour Hockey — Collège Letendre</td></tr>
<tr><td style="border:1px solid #ddd;padding:10px;background:#f0f7ff;"><b>Date d'évaluation</b></td><td style="border:1px solid #ddd;padding:10px;">[exemple]</td></tr>
</table>

<p style="font-size:12px;color:#666;background:#fff8e1;padding:10px;border-radius:4px;">
<b>Note importante :</b> les frais d'évaluation de 50 $ déjà acquittés ne sont pas remboursables, conformément à nos conditions générales.
</p>

<p style="margin-top:20px;">Suivez votre statut depuis votre espace personnel :</p>
<p style="text-align:center;margin:24px 0;"><a href="https://escadron.odoo.com/mon-espace" style="background:#0c477f;color:#fff;padding:12px 24px;border-radius:4px;text-decoration:none;font-weight:bold;">Mon espace parent</a></p>

<p style="color:#666;font-size:12px;">Cordialement,<br/>L'équipe Escadron</p>
</div>
</div>
</div>
</div>

## 10. 💰 Exemples de factures



<p>Les deux factures émises automatiquement par le système, telles que reçues par le parent dans son portail.</p>
<div class="invoice-grid">

<!-- Facture évaluation 50$ -->
<div class="invoice-box">
<div class="invoice-box-header">
<div class="invoice-box-title">Facture d'évaluation</div>
<div class="invoice-box-when">📨 Émise auto au bouton « Approuver »</div>
</div>
<div class="invoice-box-body">
<div class="inv-doc">
<div class="inv-doc-header">
<div class="inv-doc-logo">ESCADRON</div>
<div class="inv-doc-num">Facture <b>INV/2026/00005</b><br/>Date : 2 mai 2026<br/>Échéance : 16 mai 2026</div>
</div>
<div class="inv-doc-bill">
<div><b>Facturé à :</b><br/>Sophie Bélanger<br/>123 rue de l'Érable<br/>Laval, QC H7N 2A4</div>
</div>
<table class="inv-doc-lines">
<tr><th>Description</th><th>Qté</th><th>Prix unit.</th><th>Montant</th></tr>
<tr><td>Évaluation Escadron 2026-2027 — Hockey<br/><small>Frais d'évaluation pour Alex Bélanger</small></td><td>1</td><td>50.00 $</td><td>50.00 $</td></tr>
</table>
<table class="inv-doc-totals">
<tr><td>Sous-total</td><td>50.00 $</td></tr>
<tr><td>TPS (5%)</td><td>2.50 $</td></tr>
<tr><td>TVQ (9.975%)</td><td>4.99 $</td></tr>
<tr class="inv-doc-grand"><td><b>Total à payer</b></td><td><b>57.49 $</b></td></tr>
</table>
<div class="inv-doc-pay">
<a href="#" class="inv-doc-pay-btn">💳 Payer cette facture</a>
</div>
</div>
</div>
</div>

<!-- Facture saison 1500$ avec 3 versements -->
<div class="invoice-box">
<div class="invoice-box-header">
<div class="invoice-box-title">Facture saison (3 versements)</div>
<div class="invoice-box-when">📨 Émise auto au bouton « Marquer Sélectionné »</div>
</div>
<div class="invoice-box-body">
<div class="inv-doc">
<div class="inv-doc-header">
<div class="inv-doc-logo">ESCADRON</div>
<div class="inv-doc-num">Facture <b>INV/2026/00006</b><br/>Date : 22 août 2026<br/>Conditions : 3 versements</div>
</div>
<div class="inv-doc-bill">
<div><b>Facturé à :</b><br/>Sophie Bélanger<br/>123 rue de l'Érable<br/>Laval, QC H7N 2A4</div>
</div>
<table class="inv-doc-lines">
<tr><th>Description</th><th>Qté</th><th>Prix unit.</th><th>Montant</th></tr>
<tr><td>Saison Escadron 2026-2027 — Hockey<br/><small>Frais de saison pour Alex Bélanger — Collège Letendre</small></td><td>1</td><td>1500.00 $</td><td>1500.00 $</td></tr>
</table>
<table class="inv-doc-totals">
<tr><td>Sous-total</td><td>1500.00 $</td></tr>
<tr><td>TPS (5%)</td><td>75.00 $</td></tr>
<tr><td>TVQ (9.975%)</td><td>149.63 $</td></tr>
<tr class="inv-doc-grand"><td><b>Total</b></td><td><b>1724.63 $</b></td></tr>
</table>
<div class="inv-doc-schedule">
<div class="inv-doc-schedule-title">📅 Échéancier de paiement</div>
<table class="inv-doc-schedule-table">
<tr><th>#</th><th>Date d'échéance</th><th>Montant</th></tr>
<tr><td>1/3</td><td>20 nov. 2026 (J+90)</td><td>574.92 $</td></tr>
<tr><td>2/3</td><td>4 mars 2027 (J+195)</td><td>574.85 $</td></tr>
<tr><td>3/3</td><td>4 juin 2027 (J+285)</td><td>574.86 $</td></tr>
</table>
</div>
<div class="inv-doc-pay">
<a href="#" class="inv-doc-pay-btn">💳 Payer le 1er versement</a>
</div>
</div>
</div>
</div>

</div>


## 11. Annexe technique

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

*Dernière mise à jour : 2026-05-03 — Section détail des portails ajoutée*
