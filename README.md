# SPATIAL AI — backend

Services de la plateforme SPATIAL AI (Université Numérique Cheikh Hamidou Kane). Dépôt compagnon : `spatial-ai-frontend`.

**Licence : [MIT](LICENSE)** — logiciel libre : chacun peut utiliser, modifier et redistribuer ce code, y compris commercialement.

## État

Squelette uniquement. Le backend démarre en phase 2 (après validation de la perception en phase 0 et du moteur gestuel en phase 1).

## Prévu

| Dossier | Rôle |
|---|---|
| `services/gateway` | seul point exposé : authentification, licences, limites |
| `services/scene-sync` | WebSocket, état des scènes, transfert entre écrans |
| `services/hologram` | relief, profondeur, image→3D (GPU) |
| `services/voice`, `services/orchestrator` | commandes vocales, intentions validées par liste blanche |
| `services/twin` | Digital Twin en lecture seule |
| `services/connecteur-jumeaux` | client d'API vers Jumeaux Numériques (projet séparé : on n'en touche pas le code) |
| `contracts/` | schémas d'événements et OpenAPI, source de vérité dont le frontend génère ses types |
| `infra/` | Docker Compose (réseaux public / interne / données), CI |

Rien ne doit contenir de secret : les valeurs sensibles vivent hors dépôt (`.env`, Docker secrets).
