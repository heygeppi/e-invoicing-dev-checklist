# Comparatif 3 PDP — Point de départ pour développeurs (décembre 2026)

> ⚠️ **Disclaimer important** : Tarifs, SLA, endpoints API, fonctionnalités et conditions évoluent rapidement. **Vérifiez toujours auprès de la PDP avant tout engagement.** Ce tableau est un point de départ pour orienter votre recherche, pas un contrat ni une recommandation définitive.

---

## Tableau comparatif

| Critère | **Chorus Pro** (Portail public / État) | **Generix** (PDP privée, SaaS) | **Tessi** (PDP privée, SaaS) |
|---------|----------------------------------------|--------------------------------|------------------------------|
| **Statut juridique** | Service public (DGFiP) | PDP agréée (immmatriculée) | PDP agréée (immmatriculée) |
| **Modèle économique** | **Gratuit** (volume illimité) | Sur devis (souvent €/facture + abonnement) | Sur devis (souvent €/facture + abonnement) |
| **API technique** | REST + SOAP (legacy, doc PDF) | REST moderne + Webhooks | REST + Webhooks |
| **Documentation API** | PDF technique (pas OpenAPI/Swagger public) | Portail développeur + OpenAPI | Portail développeur + OpenAPI |
| **Sandbox / Préprod** | ✅ Oui (chorus-pro.gouv.fr) | ✅ Oui | ✅ Oui |
| **SDK officiel** | ❌ Non (exemples code dans doc PDF) | ✅ TypeScript / Java | ✅ TypeScript / Java |
| **Support développeur** | Forum / Email (délai variable) | ✅ Dédié (Slack/Email/Phone) | ✅ Dédié (Slack/Email/Phone) |
| **Formats supportés** | Factur-X, UBL 2.1, Peppol BIS 3.0 | Factur-X, UBL 2.1, Peppol BIS 3.0, XRechnung | Factur-X, UBL 2.1, Peppol BIS 3.0, XRechnung |
| **Signature électronique** | Incluse (RGS** / eIDAS) | Incluse (eIDAS qualified) | Incluse (eIDAS qualified) |
| **Gestion des erreurs EN 16931** | Codes standard + messages FR | Codes standard + explication détaillée | Codes standard + explication détaillée |
| **Webhooks** | ⚠️ Limités (polling souvent nécessaire) | ✅ Complets (statut, réception, erreur) | ✅ Complets (statut, réception, erreur) |
| **Annuaire Peppol (SMP)** | Intégré (annuaire national) | Propre SMP + annuaire Peppol | Propre SMP + annuaire Peppol |
| **Onboarding** | Inscription en ligne (SIREN requis) | Commercial + technique (KYC) | Commercial + technique (KYC) |
| **Délai mise en prod** | 1-2 jours (après validation SIREN) | 2-4 semaines (selon volume) | 2-4 semaines (selon volume) |
| **Idéal pour** | • Petits volumes / budget 0<br>• B2G (marchés publics) obligatoires<br>• Tests / POC / MVP<br>• Entreprises sans PDP privée | • SaaS/ERP volume moyen (1k-100k factures/mois)<br>• Besoin support fort & réactif<br>• Intégration moderne (TypeScript SDK)<br>• Multi-pays (FR + EU) | • Grands comptes / volumes élevés<br>• Conformité renforcée (secteurs régulés)<br>• Accompagnement projet dédié<br>• Intégration complexe multi-flux |
| **Points de vigilance** | • API legacy (SOAP) → wrapper nécessaire<br>• Webhooks limités → polling<br>• Support lent (service public)<br>• Pas de SDK → plus de code boilerplate | • Coût variable selon volume<br>• Engagement contractuel souvent 12-24 mois<br>• Dépendance fournisseur unique | • Coût variable selon volume<br>• Engagement contractuel souvent 12-24 mois<br>• Dépendance fournisseur unique |
| **Lien sandbox / dev** | <https://chorus-pro.gouv.fr> | <https://www.generixgroup.com/fr/solutions/facturation-electronique/> | <https://www.tessi.eu/solutions/facturation-electronique/> |
| **Contact commercial** | N/A (service public) | <https://www.generixgroup.com/fr/contact/> | <https://www.tessi.eu/contact/> |

---

## Comment choisir ? (Arbre de décision rapide)

```
┌─ Avez-vous un budget pour la PDP ? (€/facture + abonnement)
│
├─ NON → **Chorus Pro** (gratuit, illimité)
│   └─ Acceptez-vous : API legacy, pas de SDK, support lent, polling ?
│       ├─ OUI → Chorus Pro
│       └─ NON → Vous avez besoin d'un budget (réévaluez)
│
└─ OUI → Besoin support dédié + SDK moderne + webhooks complets ?
    │
    ├─ Volume < 100k factures/mois, multi-pays EU → **Generix**
    │
    └─ Volume > 100k factures/mois, secteur régulé, accompagnement projet → **Tessi**
```

---

## Autres PDP à surveiller (liste non exhaustive)

| PDP | Spécificité | Lien |
|-----|-------------|------|
| **Sage** | Intégré à Sage 100/1000, forte base installées FR | <https://www.sage.com/fr-fr/facturation-electronique/> |
| **Cegid** | Intégré Cegid Quadra/Loop, experts-comptables | <https://www.cegid.com/fr/solutions/facturation-electronique/> |
| **Esker** | Automatisation P2P/O2C, gros volumes | <https://www.esker.com/fr/solutions/facturation-electronique/> |
| **ITESOFT** | Capture + process, forte conformité | <https://www.itesoft.com/fr/facturation-electronique> |
| **Fluxym** | Spécialiste Peppol, expertise technique | <https://www.fluxym.com/> |
| **Tenor** (ex-Talentia) | ERP + facturation, mid-market | <https://www.tenor.software/> |

> La liste officielle des PDP immatriculées : <https://www.impots.gouv.fr/portail/facturation-electronique/pdp>

---

## Checklist avant de signer avec une PDP privée

- [ ] **Devis écrit** : prix par facture (émission/réception), abonnement mensuel, volume inclus, dépassement
- [ ] **SLA contractuel** : disponibilité API (99.9% ?), temps de réponse support, pénalités
- [ ] **Portabilité** : comment récupérer vos factures / changer de PDP ? (export UBL/Factur-X complet)
- [ ] **Sandbox illimitée** : accès dev sans limite de temps, données de test réalistes
- [ ] **SDK à jour** : versionnpm/GitHub, changelog, exemples TypeScript qui compilent
- [ ] **Webhooks complets** : `accepted`, `rejected`, `error`, `received` + retry policy documentée
- [ ] **Annuaire Peppol** : votre SMP géré par eux ? lookup destinataires inclus ?
- [ ] **Conformité RGPD** : DPA signé, sous-traitants listés, transfert hors UE ?
- [ ] **Réversibilité** : clause de sortie, délai, format de restitution des données
- [ ] **Références clients** : 2-3 SaaS/ERP similaires au vôtre qui témoignent

---

## Méthodologie

Ce comparatif est basé sur :
- Documentation publique des 3 PDP (sites web, docs techniques accessibles)
- Retours développeurs sur forums techniques (GitHub, dev.to, Stack Overflow)
- Spécifications DGfip / Peppol officielles
- **Pas d'appel commercial, pas de démo vendeur, pas de NDA.**

**Date de dernière mise à jour :** 22 décembre 2026  
**Prochaine révision prévue :** 15 janvier 2027 (si demande prouvée)

---

*Fait partie du test de demande H-FACTURE-ELECTRONIQUE-DEV (GEPPI Genesis). Voir `CHECKLIST.md` pour la checklist 10 points et `STACK.md` pour les packages npm recommandés.*