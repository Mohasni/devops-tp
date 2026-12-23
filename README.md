# TP DevOps : Jenkins, Docker, Kubernetes

> Une petite application Node.js sert de support à une chaîne CI/CD complète. Travail pratique de formation, 2026.

```mermaid
flowchart LR
    G["Git"] --> I["npm install"] --> T["Tests Jest"] --> B["Image Docker"] --> P["Docker Hub"] --> K["Kubernetes"]
```

## Contenu

| Fichier | Rôle |
|---|---|
| [`Jenkinsfile`](Jenkinsfile) | Pipeline déclaratif : installation, tests, image, publication, déploiement |
| [`Dockerfile`](Dockerfile) | Image Node.js Alpine |
| [`deployment.yaml`](deployment.yaml) | 2 réplicas, limites de mémoire et de processeur, sondes de vie et de disponibilité |
| [`service.yaml`](service.yaml) | Exposition de l'application (NodePort) |
| [`tests/`](tests/) | Tests unitaires Jest |

Les identifiants Docker Hub viennent du coffre de Jenkins, jamais du code.

## Limites connues

C'est un TP, pas une chaîne de production :
- si Docker Hub ou Kubernetes n'est pas configuré, l'étape affiche un message et le pipeline continue ;
- les notifications par email sont de simples messages dans le journal ;
- le pipeline utilise des commandes Windows (`bat`).

## Lancer l'application

```bash
npm install
npm test
npm start
```

L'application répond sur le port 3000, et son état sur `/health`.

---

**Mohamed Hasni** · Concepteur Développeur d'Applications (titre RNCP niveau 6) · [Mon profil](https://github.com/Mohasni)
