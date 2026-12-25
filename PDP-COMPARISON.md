# Comparatif PDP/PA — Point de départ pour développeurs qui intègrent la facturation électronique (décembre 2026)

> ⚠️ **Disclaimer important** : Tarifs, SLA, endpoints API, fonctionnalités et conditions évoluent rapidement. **Vérifiez toujours auprès de la PDP/PA avant tout engagement.** Ce tableau est un point de départ pour orienter votre recherche, pas un contrat ni une recommandation définitive.

## Ce que ce comparatif ne fait PAS (et pourquoi vous êtes ici)

Les comparateurs grand public (comparateur-efacturation.fr, comparateurfacturation.fr, Facturoscope, les sites des PA) répondent déjà bien à « **quelle PA choisir pour mon entreprise ?** ». C'est le bon réflexe pour un DAF, un expert-comptable ou un dirigeant.

Ce repo répond à une question différente : **« comment je code mon intégration, par où je commence, et comment je valide avant de signer ? »** — pour un développeur SaaS/ERP/comptabilité. Concrètement :

- **Checklist 10 points** d'implémentation (voir `CHECKLIST.md`)
- **Stack npm recommandée** : générateurs Factur-X/UBL, validateurs EN 16931, SDKs Peppol (voir `STACK.md`)
- **Critères développeur** dans le choix de la PA : qualité de l'API, sandbox, webhooks, SDK, docs OpenAPI
- **Checklist avant signature** d'une PA privée (10 questions techniques)

Si vous cherchez un comparatif généraliste des PDP, utilisez l'annuaire officiel ou un comparateur public ; si vous cherchez à **implémenter**, ce repo est fait pour vous.

## Tableau comparatif (critères développeur)

| Critère | **Chorus Pro** (portail public / État) | **PDP privées SaaS** (ex. B2Brouter, Generix, Tessi, Complyance, etc. — 158+ immatriculées DGFiP) |
|---------|----------------------------------------|--------------------------------|
| **Statut juridique** | Service public (DGFiP) | PDP agréées (immatriculées DGFiP, ex-« PDP » → « PA » depuis la réforme de terminologie) |
| **Modèle économique** | **Gratuit** (volume illimité) | Sur devis / par volume ; plans gratuits souvent limités (ex. 24 transactions/an) |
| **API technique** | REST + SOAP (legacy, doc PDF) | REST + Webhooks ; certaines API multi-pays (B2Brouter, Clearvo, Complyance…) |
| **Authentification API (2026-2027)** | **OAuth2 (migration en cours)** — fin de l'authentification par certificat numérique | Variable : API key, OAuth2 client-credentials, signature |
| **Documentation développeur** | PDF technique (pas de Swagger public) | Guides développeur, OpenAPI, sandbox, exemples code |
| **Sandbox / staging** | ✅ Oui (qas.facturation.chorus-pro.gouv.fr/annuaire) | ✅ Oui chez la plupart (B2Brouter sandbox sans engagement, etc.) |
| **SDK officiel** | ❌ Non (exemples dans doc PDF) | ⚠️ Variable : SDKs chez certains, pas de SDK chez d'autres |
| **Webhooks / statuts** | ⚠️ Limités (polling souvent nécessaire) | ✅ Complets chez les SaaS (dépôt → accepté/refusé/reçu) |
| **Formats supportés** | Factur-X, UBL 2.1, Peppol BIS 3.0, CII/EN16931 | Factur-X, UBL 2.1, Peppol BIS 3.0, CII ; certains ajoutent XRechnung/ZUGFeRD (multi-pays) |
| **e-reporting (DGFiP)** | ✅ Natif (déclaration fiscale intégrée) | ✅ Chez les PA qui intègrent le flux 10 / e-reporting (variable, à vérifier) |
| **Annuaire Peppol (SMP)** | Intégré (annuaire national) | Propre SMP + annuaire Peppol, ou raccordement au national |
| **Onboarding** | Inscription en ligne (SIREN requis) | Commercial + technique (KYC) ; certains onboarding API (B2Brouter eDocSync) |
| **Idéal pour** | B2G (marchés publics), zéro budget, POC, volumes faibles | SaaS/ERP qui veulent une API moderne, webhooks, multi-pays, volume élevé |
| **Points de vigilance** | API legacy (SOAP), pas de SDK, support lent | Coût variable, engagement 12-24 mois, dépendance fournisseur |

> **Note de terminologie** : depuis la réforme, on parle de **Plateformes Agréées (PA)** ; le terme « PDP » (Plateforme de Dématérialisation Partenaire) reste usuel. L'annuaire officiel DGFiP recense **159 immatriculations (158 opérateurs) au 11/12/2026**.

## Comment choisir ? (Arbre de décision — version développeur)

```
┌─ Vous devez INTÉGRER la facturation électronique dans un logiciel ?
│
├─ Non → vous êtes au mauvais endroit : allez sur un comparateur grand public
│
└─ Oui →
   │
   ├─ Vous devez traiter des B2G (marchés publics) ou vous n'avez aucun budget
   │   → Chorus Pro (gratuit, illimité) — acceptez le legacy (SOAP, polling)
   │
   ├─ Vous voulez une API moderne + webhooks + multi-pays EU
   │   → PA privée SaaS avec API (ex. B2Brouter, Complyance, Clearvo, Generix, Tessi…)
   │   → Demandez le devis, le plan sandbox, et vérifiez la checklist « avant signature »
   │
   └─ Vous voulez un outil de contrôle/qualité de vos factures AVANT envoi
       → Voir STACK.md : @attestwire/en16931 (validation hors-ligne, SARIF, CI)
       → Voir PDP-COMPARISON : sandbox pour tester en préprod
```

## Autres PDP à connaître (non exhaustif)

| PDP | Spécificité développeur | Lien |
|-----|-------------------------|------|
| **B2Brouter** | API REST multi-pays, sandbox gratuit, eDocSync (marque blanche éditeurs), PDP FR #0028 depuis 12/2025 | b2brouter.net |
| **Complyance** | API facturation électronique, conformité FR | complyance.io |
| **Clearvo** | API multi-pays (FR PDP + Peppol), sandbox sans engagement | clearvo.io |
| **Sage** | Intégré Sage 100/1000, forte base installée FR | sage.com/fr-fr |
| **Cegid** | Intégré Cegid Quadra/Loop, expert-comptables | cegid.com |
| **Esker** | Automatisation P2P/O2C, gros volumes | esker.com |
| **Fluxym** | Spécialiste Peppol, expertise technique | fluxym.com |

> **Chorus Pro B2G (marchés publics) — migration OAuth2**
> Chorus Pro bascule de l'authentification par **certificat numérique** vers **OAuth2**. Si vous intégrez Chorus Pro B2G en 2027, **assumez que c'est OAuth2** (jeton court + refresh). Consultez le calendrier de migration officiel sur [chorus-pro.gouv.fr/documentation-technique/](https://chorus-pro.gouv.fr/documentation-technique/).
> Les flux B2B Peppol / PA privées ne sont pas impactées par cette migration.

> La liste officielle des PA immatriculées : <https://facturation.chorus-pro.gouv.fr/annuaire> (ou data.gouv.fr : jeu de données « Plateformes Agréées de facturation électronique (PA / ex-PDP) — annuaire DGFiP »).

## Checklist avant de signer avec une PA privée (10 questions techniques)

- [ ] **Devis écrit** : prix par facture (émission/réception), abonnement mensuel, volume inclus, dépassement
- [ ] **SLA contractuel** : disponibilité API (99.9% ?), temps de réponse support, pénalités
- [ ] **Portabilité** : comment récupérer vos factures / changer de PA ? (export UBL/Factur-X complet)
- [ ] **Sandbox illimitée** : accès dev sans limite de temps, données de test réalistes
- [ ] **SDK à jour** : versions npm/Python/Java, changelog, exemples TypeScript qui compilent
- [ ] **Webhooks complets** : `accepted`, `rejected`, `error`, `received` + retry policy documentée
- [ ] **Annuaire Peppol** : votre SMP géré par eux ? lookup destinataires inclus ?
- [ ] **Conformité RGPD** : DPA signé, sous-traitants listés, transfert hors UE ?
- [ ] **Réversibilité** : clause de sortie, délai, format de restitution des données
- [ ] **Références clients** : 2-3 SaaS/ERP similaires au vôtre qui témoignent

## Méthodologie

Ce comparatif est basé sur :
- Documentation publique des PDP/PA (sites web, docs techniques accessibles)
- Annuaire officiel DGFiP + jeu de données open data data.gouv.fr
- Spécifications DGFiP / Peppol officielles
- **Pas d'appel commercial, pas de démo vendeur, pas de NDA.**

**Date de dernière mise à jour :** 25 décembre 2026 (ajout : B2Brouter/Complyance/Clearvo, note PDP↔PA, annuaire officiel, différenciation développeur, migration OAuth2 Chorus Pro B2G)
**Prochaine révision prévue :** 15 janvier 2027 (si demande prouvée)

---

*Fait partie du test de demande H-FACTURE-ELECTRONIQUE-DEV (GEPPI Genesis). Voir `CHECKLIST.md` pour la checklist 10 points et `STACK.md` pour les packages npm recommandés.*
