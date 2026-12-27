<p align="center"><img src="assets/banner.png" alt="Kassi, la caisse hors ligne des commerçants du Bénin" width="100%"></p>

<p align="center">
  <img alt="Offline-first" src="https://img.shields.io/badge/offline--first-oui-0F6E56">
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-TypeScript-3178C6?logo=react&logoColor=white">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-backend-000000?logo=rust">
  <img alt="Code privé" src="https://img.shields.io/badge/code_source-priv%C3%A9-lightgrey">
</p>

<p align="center">
  <a href="#démo">Démo</a> · <a href="#fonctionnalités">Fonctionnalités</a> · <a href="#architecture">Architecture</a> · <a href="#suivre-le-projet">Suivre le projet</a>
</p>

> Ce dépôt **présente** Kassi. Il ne contient pas le code source.

## Pourquoi

Un commerçant doit suivre sa caisse, son stock, ses crédits et ses factures, souvent sans comptable et avec une connexion instable. Kassi est **hors ligne d'abord** : la base locale fait foi et la vente ne dépend pas du réseau.

## Démo

<p align="center"><img src="assets/demo.gif" alt="Vente, facture et salle de restaurant dans Kassi" width="100%"></p>

▶️ [Vidéo complète (1 min 23)](media/kassi-demo.mp4) · toutes les données affichées sont fictives.

## Fonctionnalités

| Vendre | Facturer |
|:--:|:--:|
| ![Caisse](assets/caisse.png) | ![Facture au format DGI](assets/facture.png) |
| Espèces, Mobile Money, crédit, carte cadeau | Format DGI, connexion EMECEF, TPS ou TVA 18 % |
| **Gérer le stock** | **Piloter** |
| ![Stock](assets/stock.png) | ![Tableau de bord](assets/stats.png) |
| Alertes, ruptures, magasin, fournisseurs | Ventes, comptabilité, bilan, exports |
| **Servir en salle** | **Encaisser par table** |
| ![Plan de salle en 3D](assets/salle.png) | ![Addition d'une table](assets/table.png) |
| Plan en 3D, cuisine, réservations | Une addition par table, sans ressaisie |

<details>
<summary><b>Modules activables et mise en service EMECEF</b></summary>

![Modules](assets/modules.png)
![EMECEF](assets/emecef.png)

</details>

> La facture présentée est un exemple : le code MECeF et le QR sont délivrés uniquement par la DGI.

## Architecture

```mermaid
flowchart LR
  UI["Interface<br/>React · TypeScript"] --> Core["Cœur Tauri<br/>Rust"]
  Core --> DB[("SQLite chiffrée")]
  Core <-->|réseau local| Postes["Autres caisses<br/>et téléphones"]
  Core -.->|quand Internet est disponible| DGI["DGI · EMECEF"]
```

**Principes de conception :** base chiffrée au repos, vente atomique, rôles et droits, journal des actions sensibles.

## Suivre le projet

- **Watch → Custom → Releases** pour être prévenu des nouveautés.
- ⭐ pour soutenir le projet.
- [Proposer une idée ou poser une question](../../issues/new).
- Les évolutions sont notées dans le [journal](CHANGELOG.md).

## Auteur

**Gilchrist DEGBO** · développement · [GitHub](https://github.com/Bigueed) · [LinkedIn](https://www.linkedin.com/in/bigueed/)

---
© Kassi. Tous droits réservés.
