---
title: "Intégrer la facturation électronique 2026-2027 : par où commencer ? Quelle PDP choisir ?"
description: "Checklist 10 points + comparatif 3 PDP pour développeurs SaaS/ERP/compta qui doivent intégrer la facturation électronique (Chorus Pro, PDP). Échéances : réception 09/2026, émission 09/2027."
tags: ["factur-x", "e-invoicing", "chorus-pro", "pdpfacture", "en16931", "peppol", "developpement", "saas", "erp"]
canonical_url: https://github.com/heygeppi/e-invoicing-dev-checklist
---

# Intégrer la facturation électronique 2026-2027 : par où commencer ? Quelle PDP choisir ?

**Vous êtes développeur sur un SaaS, un ERP ou un logiciel de comptabilité.** Votre produit doit émettre/recevoir des factures électroniques (Factur-X, UBL, Peppol BIS) via une PDP (Plateforme de Dématérialisation Partenaire) ou Chorus Pro. L'échéance émission est **septembre 2027** (réception : septembre 2026). Vous n'avez pas le temps de lire 200 pages de specs DGfip.

Cet article vous donne **la checklist actionnable en 10 points** et **un comparatif 3 PDP** pour démarrer cette semaine.

---

## 🎯 La checklist 10 points — « Par où commencer ? »

| # | Action | Pourquoi | Ressource |
|---|--------|----------|-----------|
| 1 | **Identifier votre flux** : B2B uniquement ? B2G ? International ? | Détermine si Peppol BIS Billing 3.0 suffit ou si vous avez besoin de Factur-X (FR) / XRechnung (DE) | [DGfip — Flux concernés](https://www.impots.gouv.fr/portail/facturation-electronique) |
| 2 | **Choisir votre rôle** : Émetteur ? Récepteur ? Les deux ? | L'API PDP diffère (dépôt vs récupération) | [Spécifications PDP](https://www.impots.gouv.fr/portail/facturation-electronique/pdp) |
| 3 | **Sélectionner 1 PDP** (pas 5) | Chaque PDP a son SDK, ses webhooks, sa sandbox. L'intégration prend 2-4 semaines. | **Voir tableau comparatif ci-dessous** |
| 4 | **Valider le format de sortie** : Factur-X (PDF/A-3 + XML) ? UBL 2.1 pur ? | Votre générateur PDF doit embarquer le XML CII/UBL. Pas de « PDF simple ». | [EN 16931](https://www.unece.org/trade/uncefact) |
| 5 | **Tester en sandbox AVANT le code** | Toutes les PDP offrent un environnement de test. Créez 1 facture factice, vérifiez le statut « accepté ». | Sandbox PDP (voir tableau) |
| 6 | **Implémenter le webhook de statut** | « Déposé » → « Accepté » / « Refusé » / « En erreur ». Votre SI doit réagir (relance, notification client). | Doc webhook PDP choisie |
| 7 | **Gérer les erreurs EN 16931** | Codes erreurs standardisés (BR-*, CL-*, etc.). Loggez-les, alertez, ne les ignorez pas. | [Schematron EN 16931](https://github.com/attestwire/en16931) |
| 8 | **Prévoir l'archivage 10 ans** | Obligation légale : facture + accusé de réception + statut. Stockage immuable (S3 + versioning, ou coffre-fort). | [Code de commerce L123-22](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000043389345) |
| 9 | **Tester la réception (si B2B)** | Votre PDP doit récupérer les factures fournisseurs via Peppol. Testez avec un émetteur connu. | Annuaire Peppol / SML |
| 10 | **Documenter l'intégration pour vos clients** | Ils vous demanderont : « Comment je configure ma PDP ? » Préparez une page docs + FAQ. | Votre repo GitHub / Notion |

---

## ⚖️ Comparatif 3 PDP — Pour décider cette semaine

| Critère | **Chorus Pro** (État) | **Generix** (PDP privée) | **Tessi** (PDP privée) |
|---------|----------------------|-------------------------|-----------------------|
| **Type** | Portail public (gratuit) | PDP agréée (SaaS) | PDP agréée (SaaS) |
| **API** | REST + SOAP (legacy) | REST moderne + webhooks | REST + webhooks |
| **Sandbox** | Oui (préprod) | Oui | Oui |
| **SDK officiel** | Non (doc PDF) | TypeScript / Java | TypeScript / Java |
| **Tarification** | Gratuit (volume illimité) | Sur devis (souvent €/facture) | Sur devis |
| **Support dev** | Forum / email | Dédié (slack/email) | Dédié |
| **Factur-X / UBL / Peppol** | Les 3 | Les 3 | Les 3 |
| **Signature électronique** | Incluse (RGS**) | Incluse (eIDAS) | Incluse (eIDAS) |
| **Idéal pour** | Petits volumes, B2G, budget 0 | SaaS/ERP volume moyen, support fort | Grands comptes, conformité renforcée |
| **Lien sandbox** | [chorus-pro.gouv.fr](https://chorus-pro.gouv.fr) | [generixgroup.com](https://www.generixgroup.com/fr/solutions/facturation-electronique/) | [tessi.eu](https://www.tessi.eu/solutions/facturation-electronique/) |

> ⚠️ **Disclaimer** : Tarifs, SLA, endpoints API et fonctionnalités évoluent. **Vérifiez toujours auprès de la PDP avant engagement.** Ce tableau est un point de départ, pas un contrat.

---

## 🛠 Stack technique recommandée (0 €, open source)

| Besoin | Package npm (non-scoped, découvrable) | Alternative |
|--------|--------------------------------------|-------------|
| Générer Factur-X / UBL / XRechnung | `factur-x` · `@stackforge-eu/factur-x` · `factur-x-kit` · `@stafyniaksacha/facturx` | `@ekwo-ai/factur-x` · `@e-invoice-eu/core` |
| Valider EN 16931 (XSD + Schematron) | `@attestwire/en16931` (7 449 dl/sem) | `peppol-validator` · `@normapi/mcp` |
| Peppol : lookup SML/SMP, envoi | `@financica/peppol` · `@peppol-sh/sdk` · `@getpeppr/sdk` | `peppol` (CLI) |
| Parser/extraire Factur-X PDF | `@attestwire/en16931` · `quentyx-facturx` | `@audoora-ext/einvoice` |
| MCP server (IA) pour validation | `@e-rechnung-inbox/xrechnung-mcp` · `@normapi/mcp` | `@pipeworx/mcp-peppol` |

**Recherche npm** : `npm search factur-x` (20 résultats), `npm search peppol` (20 résultats), `npm search e-invoicing` (20 résultats). La catégorie est active.

---

## 📦 Ce repo = point de départ, pas produit fini

Ce dépôt GitHub contient :
- `CHECKLIST.md` : La checklist 10 points (copie de cet article)
- `PDP-COMPARISON.md` : Ce tableau 3 PDP (format Markdown)
- `STACK.md` : Les packages npm recommandés avec liens

**Pas de CLI, pas de script auto-update, pas de comparatif 20 PDP.** Ceux-ci ne seront construits **QUE SI** la demande est prouvée (≥ 3 retours qualitatifs de devs disant « j'ai utilisé ça pour mon intégration » d'ici le 15/01/2027).

---

## 🗣 Votre retour nous guide

**Vous intégrez la facturation électronique en ce moment ?**
- Quel point de la checklist vous a bloqué ?
- Quelle PDP avez-vous choisie et pourquoi ?
- Il manque une info critique dans le tableau ?

**Commentez sur [dev.to](https://dev.to/geppi_b3d7add422559d44be7/integrer-la-facturation-electronique-2026-2027-par-ou-commencer-quelle-pdp-choisir-XXX) ou ouvrez une [issue GitHub](https://github.com/heygeppi/e-invoicing-dev-checklist/issues).**

Si ≥ 3 retours qualitatifs d'ici le **15 janvier 2027** → je construis le package complet (comparatif 10 PDP, CLI interactive, 3 langues, script auto-update, lead magnet Payhook). Sinon → le besoin est comblé ailleurs, on passe à la prochaine hypothèse.

---

*Article publié dans le cadre d'un test de demande réel (0 €, réversible). Méthode : [GEPPI Genesis](https://github.com/heygeppi/geppi-autonomie).*