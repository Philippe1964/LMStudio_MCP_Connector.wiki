# Architecture Système — Version 2.0.0

Ce document détaille l'architecture modulaire de **LM Studio MCP Connector v2.0**, basée sur une séparation stricte des responsabilités et une conception **zéro dépendance externe**.

---

## 🏛️ Vue d'Ensemble des Composants

```mermaid
flowchart TD
    subgraph Clients["Clients & Consommateurs MCP"]
        AGY["Antigravity IDE / Agent"]
        IDE["Cursor / Claude Desktop"]
        NAV["Navigateur Web (Dashboard)"]
    end

    subgraph Connector["LM Studio MCP Connector Core"]
        Bridge["Stdio JSON-RPC Handler<br/><i>(server.ts)</i>"]
        Probe["Daemon Auto-Detector<br/><i>(McpServer.probeDaemon)</i>"]
        Daemon["HTTP & SSE Daemon Server<br/><i>(daemon-server.ts - Port 9123)</i>"]
        Router["JSON-RPC Dispatcher & Tools Catalog<br/><i>(tools.ts)</i>"]
        Pool["Multi-Instance Pool Manager<br/><i>(pool-manager.ts)</i>"]
        LB["Least-Connections Load Balancer"]
        CB["Circuit Breaker & Health Poller"]
    end

    subgraph Cluster["Instances LM Studio Réparties"]
        LM1["Instance Locale GPU 1<br/><i>127.0.0.1:1234 (all)</i>"]
        LM2["Machine Réseau LAN GPU 2<br/><i>192.168.0.108:1234 (all)</i>"]
        LM3["Serveur Dédié GPU 3<br/><i>192.168.0.43:1234 (chat)</i>"]
    end

    AGY -->|stdin / stdout| Bridge
    IDE -->|stdin / stdout| Bridge
    Bridge --> Probe
    Probe -->|Si Daemon UP (HTTP :9123/mcp)| Daemon
    Probe -->|Si Daemon DOWN (Autonome)| Router

    NAV -->|HTTP GET / & SSE /api/events| Daemon

    Daemon --> Router
    Router --> Pool
    Pool --> LB
    Pool --> CB
    LB -->|Routage optimal| LM1
    LB -->|Routage optimal| LM2
    LB -->|Routage optimal| LM3
```

---

## 🔄 Flux d'Exécution & Pont Transparent (Stdio ➔ Daemon)

Le problème classique des connecteurs MCP est que chaque client (Antigravity, Cursor) lance son propre processus indépendant en arrière-plan. Cela empêche de partager des métriques, de centraliser le load balancing ou d'observer les flux.

La version 2.0 résout cela grâce à son **pont transparent** :

1. Antigravity lance la commande standard `node dist/index.js`.
2. Au démarrage, `McpServer.probeDaemon("http://127.0.0.1:9123")` envoie un ping HTTP ultra-rapide (timeout 300ms).
3. **Cas A : Le daemon tourne en arrière-plan** :
   - Le sous-processus Stdio s'abonne au daemon.
   - Toute requête JSON-RPC (`initialize`, `tools/call`) est immédiatement transmise à `http://127.0.0.1:9123/mcp`.
   - Le daemon exécute la requête dans le pool multi-machines partagé et notifie en temps réel le Dashboard Web via Server-Sent Events (SSE).
4. **Cas B : Aucun daemon n'est lancé** :
   - Le connecteur bascule instantanément en mode autonome avec son propre gestionnaire de pool local.

---

## 📦 Organisation Modulaire du Code

| Fichier source | Rôle Architectural |
| :--- | :--- |
| `src/types.ts` | Contrats TypeScript stricts : JSON-RPC 2.0, DTOs LM Studio, interfaces du Pool et constantes de repli. |
| `src/config.ts` | Résolution unifiée des flags CLI, des variables d'environnement (`.env`) et parsing d'instances. |
| `src/lmstudio-client.ts` | Client HTTP natif (`fetch`, `AbortController`) avec sondes de latence et auto-détection des modèles. |
| `src/pool-manager.ts` | Orchestrateur de résilience : registre des instances, équilibrage *Least-Connections*, failover et circuit breaker. |
| `src/tools.ts` | Catalogue des 5 outils MCP (`lmstudio_chat`, `lmstudio_health`, etc.) et logique d'exécution sécurisée. |
| `src/server.ts` | Serveur Stdio JSON-RPC avec support du proxy HTTP transparent. |
| `src/daemon-server.ts` | Serveur HTTP/SSE natif (`node:http`) hébergeant l'API REST, le point d'entrée MCP HTTP et la GUI Web. |
| `src/index.ts` | Point d'entrée exécutable (CLI, `--daemon`, `--check-health`, stdio bridge). |

