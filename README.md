# Architecture et gouvernance de l’IA

Analyste en informatique (solutions collaboratives Microsoft 365). Mon portfolio montre
comment encadrer un agent IA : identifier les risques, appliquer les contrôles, garder une preuve.

## Architecture de référence d’un agent IA sécurisé

```mermaid
flowchart LR
  A[1. Identité et MFA] --> B[2. Passerelle et garde-fous]
  B --> C[3. RAG avec filtrage ACL]
  C --> D[4. Agent à droits minimaux]
  D --> E[5. Validation humaine]
  E --> F[6. Journal d’audit]
```

## Projets

| Projet | Ce qu’il démontre | Statut |
| --- | --- | --- |
| [GraphWarden](https://github.com/lalsomde/graphwarden) | Contrôler les actions d’un agent IA | En cours |
| [Modèle de menaces Agent IA + RAG](https://github.com/lalsomde/ai-agent-rag-threat-model) | Anticiper les attaques | En cours |
| [Proof Pack de gouvernance IA](https://github.com/lalsomde/ai-governance-proof-pack) | Relier les risques aux preuves d’audit | En cours |
| [Décisions d’architecture](https://github.com/lalsomde/architecture-decisions) | Justifier les compromis | En cours |

## Du risque à la preuve

| Risque | Contrôle | Preuve attendue |
| --- | --- | --- |
| Injection de prompt indirecte | Séparation instructions / données, validation humaine | Résultats de tests |
| Divulgation de données | Filtrage par ACL, DLP en sortie | Revue des droits |
| Autonomie excessive | Politiques Rego, refus par défaut | Journal des décisions |

## Compétences

- **Gouvernance IA :** ISO/IEC 42001, Loi 25, preuves d’audit
- **Architecture et sécurité :** RAG, Zero Trust, STRIDE, ADR
- **Outils :** Microsoft 365, Entra ID, Purview, Sentinel, Python, PowerShell, Rego, KQL

## Certifications et formation

- AIGP, CIPP/C, SC-500, SC-401, CySA+, Security+
- SC-100 en préparation
- Maîtrise en cybersécurité, UdeS (hiver 2027)
