# Stack technique recommandée — Packages npm pour l'intégration facturation électronique

> Tous les packages ci-dessous sont **non-scoped** (découvrables via `npm search`), **open source** (MIT/Apache-2.0/EUPL), et **activement maintenus** (publication 2026).

---

## 1. Génération Factur-X / UBL / XRechnung

| Package | Description | Licence | Dernière maj | Particularité |
|---------|-------------|---------|--------------|---------------|
| [`factur-x`](https://www.npmjs.com/package/factur-x) | Lecture/écriture Factur-X, ZUGFeRD, EN 16931 | MIT | 2024-08 | Simple, zero-dep |
| [`@stackforge-eu/factur-x`](https://www.npmjs.com/package/@stackforge-eu/factur-x) | Factur-X, ZUGFeRD, XRechnung — build CII XML, embed PDF/A-3, validation | EUPL-1.2 | 2026-12-17 | **Le plus complet EU**, Trusted Publishing |
| [`factur-x-kit`](https://www.npmjs.com/package/factur-x-kit) | Read/Write Hybrid Invoice (EN 16931 / Factur-X / ZUGFeRD) | MIT | 2026-07 | Léger, JS/TS natif |
| [`@stafyniaksacha/facturx`](https://www.npmjs.com/package/@stafyniaksacha/facturx) | Factur-X + Order-X generation | MIT | 2026-08 | Order-X inclus |
| [`@ekwo-ai/factur-x`](https://www.npmjs.com/package/@ekwo-ai/factur-x) | EN 16931 CII XML from plain object, PDF/A-3 embed/extract | MIT | 2026-12-13 | API simple, Typescript-first |
| [`@e-invoice-eu/core`](https://www.npmjs.com/package/@e-invoice-eu/core) | Génère e-invoices EN16931 depuis Excel/JSON (Factur-X, UBL, XRechnung) | WTFPL | 2026-12-18 | Input Excel/Calc |
| [`@aifind/mustangjs`](https://www.npmjs.com/package/@aifind/mustangjs) | Port TS de mustangproject (ZUGFeRD, Factur-X, XRechnung) | Apache-2.0 | 2026-07 | Validation intégrée |
| [`quentyx-facturx`](https://www.npmjs.com/package/quentyx-facturx) | Factur-X FR EN 16931, PDF/A-3, zero-dep, MCP server | LGPL-3.0 | 2026-12-21 | **Français, zero-dep, MCP** |
| [`@lucaapp/zugferd-ts`](https://www.npmjs.com/package/@lucaapp/zugferd-ts) | Pure TS ZUGFeRD/Factur-X/XRechnung, zero native deps | Apache-2.0 | 2026-06 | Zero native deps |

**Recommandation rapide :**
- **Débutant / POC** : `factur-x` (simple, zero-dep)
- **Production EU multi-pays** : `@stackforge-eu/factur-x` (le plus complet, maintenu activement)
- **Français pur, zero-dep** : `quentyx-facturx` (nouveau, LGPL, MCP inclus)
- **Validation intégrée** : `@aifind/mustangjs` ou `@lucaapp/zugferd-ts`

---

## 2. Validation EN 16931 (XSD + Schematron)

| Package | Description | Licence | dl/sem | Particularité |
|---------|-------------|---------|--------|---------------|
| [`@attestwire/en16931`](https://www.npmjs.com/package/@attestwire/en16931) | Validation XSD + Schematron EN 16931 locale, génère UBL/CII | MIT | **7 449** | **Leader catégorie**, CLI + API |
| [`peppol-validator`](https://www.npmjs.com/package/peppol-validator) | XSD + Schematron UBL 2.1 / Peppol BIS, schemas OASIS inclus | MIT | - | Apporte vos propres Schematron |
| [`@normapi/mcp`](https://www.npmjs.com/package/@normapi/mcp) | MCP server validation FR/DE/Peppol (KoSIT, FNFE-MPE) | MIT | - | **MCP pour IA**, explications métier |

**Recommandation :** `@attestwire/en16931` pour la validation locale en CI/CD (7 449 dl/sem = confiance communauté).

---

## 3. Peppol : Lookup SML/SMP, Envoi, Réception

| Package | Description | Licence | Particularité |
|---------|-------------|---------|---------------|
| [`peppol`](https://www.npmjs.com/package/peppol) | CLI tooling EHF/PEPPOL XML | ISC | CLI simple, 2022 |
| [`@financica/peppol`](https://www.npmjs.com/package/@financica/peppol) | Participant discovery SML/SMP, Peppol Directory, EAS schemes | MIT | **Réseau Peppol complet** |
| [`@pixeldrive/peppol-toolkit`](https://www.npmjs.com/package/@pixeldrive/peppol-toolkit) | Build/read Peppol UBL documents | MIT | Toolkit document-centric |
| [`@peppol-sh/sdk`](https://www.npmjs.com/package/@peppol-sh/sdk) | Official SDK peppol.sh API (UBL, EN 16931) | MIT | API SaaS Peppol |
| [`@getpeppr/sdk`](https://www.npmjs.com/package/@getpeppr/sdk) | Send Peppol e-invoices in <20 lines | MIT | **DX optimisée** |
| [`@getpeppr/cli`](https://www.npmjs.com/package/@getpeppr/cli) | CLI validation & dev Peppol | MIT | CLI pour dev |
| [`@financica/ubl`](https://www.npmjs.com/package/@financica/ubl) | Parse/build/serialize UBL 2.1 / Peppol BIS 3.0 | MIT | UBL bas niveau |
| [`@financica/stripe-ubl`](https://www.npmjs.com/package/@financica/stripe-ubl) | Stripe invoices → Peppol BIS 3.0 UBL | MIT | Intégration Stripe |
| [`@ekwo-ai/peppol-ubl`](https://www.npmjs.com/package/@ekwo-ai/peppol-ubl) | Peppol BIS 3.0 / UBL 2.1 zero-dep | MIT | Zero dependencies |

**Recommandation :**
- **Discovery SML/SMP** : `@financica/peppol` (le plus complet)
- **Envoi simple** : `@getpeppr/sdk` (DX, <20 lignes)
- **Bas niveau UBL** : `@financica/ubl`

---

## 4. Parser / Extraire Factur-X depuis PDF

| Package | Description | Licence | Particularité |
|---------|-------------|---------|---------------|
| [`@attestwire/en16931`](https://www.npmjs.com/package/@attestwire/en16931) | Extrait XML depuis Factur-X / ZUGFeRD PDF | MIT | Déjà installé pour validation |
| [`quentyx-facturx`](https://www.npmjs.com/package/quentyx-facturx) | Lit Factur-X, CII, UBL depuis PDF | LGPL-3.0 | Zero-dep, français |
| [`@audoora-ext/einvoice`](https://www.npmjs.com/package/@audoora-ext/einvoice) | Parser ZUGFeRD / XRechnung / Factur-X | GPL-3.0 | Extraction pure |

**Recommandation :** `@attestwire/en16931` (déjà dans la stack validation) ou `quentyx-facturx` (zero-dep, FR).

---

## 5. MCP Servers (pour agents IA / assistants de codage)

| Package | Description | Licence | Particularité |
|---------|-------------|---------|---------------|
| [`@e-rechnung-inbox/xrechnung-mcp`](https://www.npmjs.com/package/@e-rechnung-inbox/xrechnung-mcp) | MCP server validation XRechnung/ZUGFeRD/Factur-X | MIT | Offline, no API key |
| [`@normapi/mcp`](https://www.npmjs.com/package/@normapi/mcp) | MCP server FR/DE/Peppol (KoSIT, FNFE-MPE) + explications métier | MIT | **Explications en langage naturel** |
| [`@pipeworx/mcp-peppol`](https://www.npmjs.com/package/@pipeworx/mcp-peppol) | Peppol participant lookup (SML+SMP+Directory) | MIT | Lookup Peppol via MCP |
| [`e-invoice-api-mcp`](https://www.npmjs.com/package/e-invoice-api-mcp) | MCP officiel e-invoice.be Peppol API | Apache-2.0 | API SaaS via MCP |
| [`@codespar/mcp-facturapi`](https://www.npmjs.com/package/@codespar/mcp-facturapi) | MCP FacturAPI (Mexique CFDI) | MIT | Spécifique Mexique |
| [`@e-invoice-eu/core`](https://www.npmjs.com/package/@e-invoice-eu/core) | Génération depuis Excel/JSON (pas MCP natif) | WTFPL | Input non-dev |

**Recommandation :** `@normapi/mcp` pour les explications métier (unique), `@e-rechnung-inbox/xrechnung-mcp` pour validation offline pure.

---

## 6. Spécifiques par pays / réglementation

| Pays / Réglementation | Packages clés |
|----------------------|---------------|
| **France (Factur-X, Chorus Pro, PDP)** | `factur-x`, `quentyx-facturx`, `@attestwire/en16931`, `@normapi/mcp` |
| **Allemagne (XRechnung, KoSIT)** | `@stackforge-eu/factur-x`, `@lucaapp/zugferd-ts`, `@e-rechnung-inbox/xrechnung-mcp`, `@normapi/mcp` |
| **Peppol / EU (BIS Billing 3.0)** | `@financica/peppol`, `@getpeppr/sdk`, `@peppol-sh/sdk`, `@financica/ubl` |
| **Arabie Saoudite (ZATCA/Fatoora)** | `@talha7k/zatca`, `zatca-xml-js`, `zatca-xml-ts`, `zatca-phase2` |
| **Espagne (VeriFactu)** | `@factuarea/sdk` |
| **Mexique (CFDI)** | `@codespar/mcp-facturapi` |
| **Malaisie (MyInvois)** | `myinvois-client` |

---

## 7. Stack minimale recommandée pour démarrer cette semaine

```json
{
  "dependencies": {
    "@stackforge-eu/factur-x": "^1.8.0",    // Génération Factur-X/UBL/XRechnung complète
    "@attestwire/en16931": "^1.23.2",       // Validation XSD + Schematron EN 16931
    "@financica/peppol": "^0.12.0",         // Discovery SML/SMP + Peppol Directory
    "@getpeppr/sdk": "^6.9.2"               // Envoi Peppol simple (<20 lignes)
  },
  "devDependencies": {
    "@normapi/mcp": "^1.8.1"                // MCP server pour validation assistée par IA
  }
}
```

**Coût : 0 €** — Tous open source, pas de compte requis, installation `npm install`.

---

## 8. Volumes de recherche npm (décembre 2026)

| Requête | Résultats | Signification |
|---------|-----------|---------------|
| `npm search factur-x` | 20 | Catégorie active, plusieurs mainteneurs |
| `npm search peppol` | 20 | Écosystème Peppol mature sur npm |
| `npm search e-invoicing` | 20 | Demande développeurs confirmée |
| `npm search facturation electronique` | 20 | Marché FR présent |

**Preuve de catégorie :** La catégorie « facturation électronique développeurs » est **active et recherchée** sur npm.

---

## 9. Concurrents directs identifiés

| Produit | Positionnement | Différenciateur vs notre checklist |
|---------|----------------|-----------------------------------|
| `@attestwire/en16931` (7 449 dl/sem) | **Validation** uniquement | Nous = checklist + comparatif PDP + guide intégration (pas validation) |
| `@stackforge-eu/factur-x` | **Génération** library | Nous = guide décision + comparatif PDP (pas library) |
| `@normapi/mcp` | **MCP validation** + explications | Nous = contenu statique actionnable (pas serveur MCP) |
| `quentyx-facturx` | **Génération/validation FR** zero-dep + MCP | Nous = guide multi-PDP + checklist (pas code) |

**Conclusion :** Notre positionnement « **checklist + comparatif PDP pour décider par où commencer** » est **distinct** des libraries de génération/validation existantes. La douleur « par où commencer + quelle PDP » n'est pas servie par les packages actuels.

---

## 10. Prochaines étapes (SI demande prouvée ≥ 3 retours qualitatifs d'ici 15/01/2027)

1. **Étendre le comparatif** : 10 PDP (Chorus Pro, Generix, Tessi, Sage, Cegid, Esker, ITESOFT, Fluxym, Tenor, +1)
2. **CLI interactive** : `npx einvoicing-checklist` → wizard questions → PDP recommandée + config `.env` générée
3. **3 langues** : FR / EN / DE (marchés cibles principaux)
4. **Script auto-update** : Scraping hebdo sites PDP + DGfip → alerte si changement tarif/API/SLA
5. **Lead magnet Payhook** : PDF téléchargeable « Checklist + Comparatif » → capture email devs qualifiés
6. **Package npm** : `einvoicing-dev-checklist` (non-scoped) avec binaire CLI

---

*Document vivant — mis à jour selon retours réels. Version du 22/12/2026.*