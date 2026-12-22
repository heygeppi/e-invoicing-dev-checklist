# Checklist 10 points — Intégrer la facturation électronique 2026-2027

**Cible :** Développeurs SaaS / ERP / logiciels comptabilité
**Échéances :** Réception 09/2026 · Émission 09/2027
**Source :** DGfip, spécifications PDP, EN 16931

---

## 1. Identifier votre flux
- B2B domestique (France) → Factur-X / Peppol BIS
- B2G (marchés publics) → Chorus Pro obligatoire
- International (EU) → Peppol BIS Billing 3.0 / XRechnung (DE)
- Mixte → Choisir une PDP qui gère tous les flux

**Ressource :** [DGfip — Flux concernés](https://www.impots.gouv.fr/portail/facturation-electronique)

---

## 2. Choisir votre rôle
| Rôle | Action API PDP | Webhooks à implémenter |
|------|----------------|------------------------|
| **Émetteur** | POST /invoices (dépôt facture) | `invoice.accepted`, `invoice.rejected`, `invoice.error` |
| **Récepteur** | GET /inboxes/{id}/invoices (récupération) | `invoice.received` |
| **Les deux** | Les deux flux ci-dessus | Tous les webhooks |

---

## 3. Sélectionner 1 PDP (pas 5)
Chaque PDP a son SDK, sa sandbox, ses webhooks, son processus d'onboarding.
**Temps d'intégration réel : 2-4 semaines par PDP.**
→ Voir `PDP-COMPARISON.md` pour le comparatif 3 PDP.

---

## 4. Valider le format de sortie
| Format | Usage | Contrainte technique |
|--------|-------|---------------------|
| **Factur-X** (PDF/A-3 + XML CII) | Standard FR, lisible humain + machine | PDF/A-3b, XML embarqué, signature RGS**/eIDAS |
| **UBL 2.1** (XML pur) | Peppol BIS, interop EU | Conforme Schémas UBL + Schematron EN 16931 |
| **XRechnung** (XML) | Allemagne (B2G) | Profil XRechnung 3.0 + KoSIT |

**Ne générez JAMAIS un « simple PDF » sans XML embarqué.** Ce n'est pas une facture électronique.

---

## 5. Tester en sandbox AVANT le code
Toutes les PDP offrent un environnement de test (préprod/sandbox).
1. Créez un compte développeur
2. Déposez 1 facture factice via l'UI ou l'API
3. Vérifiez le statut : `accepted` / `rejected` / `error`
4. Notez les codes erreurs EN 16931 (BR-*, CL-*, etc.)

---

## 6. Implémenter le webhook de statut
Cycle de vie minimal à gérer :
```
DEPOSÉ → [TRAITEMENT] → ACCEPTÉ  → Archivage + notification client
                ↳ REFUSÉ    → Lecture code erreur → Correction → Nouvel envoi
                ↳ ERREUR    → Alerte technique → Investigation
```

**Timeout recommandé :** 30s pour l'appel webhook, retry exponentiel (1m, 5m, 15m, 1h).

---

## 7. Gérer les erreurs EN 16931
| Code | Signification | Action |
|------|---------------|--------|
| `BR-CO-01` | Montant total ≠ somme lignes | Vérifier calculs HT/TTC/TVA |
| `BR-ADR-01` | Adresse acheteur incomplète | Exiger SIREN/SIRET + adresse complète |
| `CL-REQ-01` | Champ obligatoire manquant | Valider schéma avant envoi |
| `PEPPOL-01` | Destinataire introuvable SML | Vérifier identifiant Peppol acheteur |

**Outil recommandé :** `@attestwire/en16931` (validation locale XSD + Schematron, 7 449 dl/sem).

---

## 8. Prévoir l'archivage 10 ans (obligation légale)
**À archiver pour CHAQUE facture :**
- La facture originale (Factur-X / UBL / XRechnung)
- L'accusé de réception PDP (horodaté, signé)
- Le statut final (`accepted` / `rejected` + codes erreurs)
- Les pièces jointes éventuelles

**Stack suggérée (0 €) :**
- Stockage : S3 compatible (MinIO local, ou Cloudflare R2, ou Scaleway Object Storage)
- Immuabilité : Versioning S3 + Object Lock (si dispo) ou WORM
- Index : SQLite / PostgreSQL (métadonnées : numéro, date, montant, statut, PDP, clé S3)

**Base légale :** Code de commerce L123-22, CGI Art. 289 bis.

---

## 9. Tester la réception (si flux fournisseurs)
Votre PDP doit récupérer les factures émises par vos fournisseurs via le réseau Peppol.
1. Demandez à un fournisseur test d'envoyer une facture sur votre identifiant Peppol
2. Vérifiez la réception via webhook `invoice.received`
3. Validez le parsing UBL/CII → vos objets métier

**Annuaire Peppol :** [directory.peppol.eu](https://directory.peppol.eu) ou SML de votre PDP.

---

## 10. Documenter l'intégration pour vos clients
Vos clients (utilisateurs de votre SaaS/ERP) vous demanderont :
- « Comment je configure ma PDP dans votre logiciel ? »
- « Mon expert-comptable utilise Chorus Pro, ça marche ? »
- « Je veux changer de PDP, comment faire ? »

**Livrables minimums :**
- Page docs intégration (Markdown dans votre repo, ou Notion, ou GitBook)
- FAQ 10 questions (onboarding, erreurs fréquentes, changement PDP)
- Exemple de config `.env` / `config.yaml` par PDP supportée

---

## Références utiles
- [DGfip — Facturation électronique](https://www.impots.gouv.fr/portail/facturation-electronique)
- [Liste PDP agréées](https://www.impots.gouv.fr/portail/facturation-electronique/pdp)
- [EN 16931 — Spécification](https://www.unece.org/trade/uncefact)
- [Peppol BIS Billing 3.0](https://docs.peppol.eu/poacc/billing/3.0/)
- [Chorus Pro — Documentation technique](https://chorus-pro.gouv.fr/documentation-technique/)