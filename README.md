# Nobody Should Stay Alone

*[English version](https://github.com/samy623/Nobody-Should-Stay-Alone-Showcase)*

![Nobody Should Stay Alone](https://samy623.github.io/assets/jeu/banniere.jpg)

**1993. Ray descend seul, de nuit, dans les bureaux abandonnés d'Aldren. Le courant est coupé, et une seule zone peut être éclairée à la fois.**

Jeu d'horreur à la première personne, projet personnel en cours sous Unreal Engine 5.9. Deux parties du premier niveau sont jouables.

> Le code source reste privé. Ce dépôt présente le jeu, son architecture et ma contribution. On peut aussi [éclairer les lieux à la lampe sur mon portfolio](https://samy623.github.io/#jeu).

## Le jeu

| | |
| --- | --- |
| **Genre** | Horreur, vue à la première personne |
| **Statut** | En développement, deux parties jouables |
| **Plateforme** | Windows |
| **Textes** | Français et anglais |

- **Choisir où l'on accepte le noir.** Éclairer une zone éteint toutes les autres. On apprend les lieux dans la lumière, puis on y repasse sans elle.
- **Compter ses piles.** Une pile de lampe dure quatre minutes, et plus on reste dans le noir, plus il s'y passe de choses.
- **Lire et écouter.** Les réponses sont dans les notes et les cassettes de ceux qui travaillaient là.

## Captures

| | |
| --- | --- |
| ![Bureaux](https://samy623.github.io/assets/jeu/bureaux.jpg) | ![Poste de travail](https://samy623.github.io/assets/jeu/poste.jpg) |
| ![Atelier de l'électricien](https://samy623.github.io/assets/jeu/atelier.jpg) | ![Salle du générateur](https://samy623.github.io/assets/jeu/generateur.jpg) |
| ![Monte-charge](https://samy623.github.io/assets/jeu/monte-charge.jpg) | ![Comptoir d'accueil](https://samy623.github.io/assets/jeu/comptoir.jpg) |

## Architecture

Les règles du jeu vivent dans un module C++ à part, qui n'utilise que le module de base `Core` d'Unreal : ni acteurs, ni niveaux, ni rendu. Le reste du jeu les affiche, les fait entendre et leur transmet le temps et les touches.

```mermaid
flowchart LR
  subgraph J[Module du jeu, Unreal Engine]
    P[Joueur et commandes]
    S[Scène : lumières, sons, portes]
    E[Écran, menus, sous-titres]
  end
  subgraph D[Module des règles, C++]
    R[Lampe, piles, inventaire, énigmes, déroulé]
  end
  P --> R
  E --> R
  S --> R
  R -. interfaces .-> S
```

**Pourquoi cette séparation.** Une règle comme « la pile se vide en quatre minutes » se teste en quelques millisecondes, sans ouvrir l'éditeur ni charger un niveau. Les règles annoncent ce qui se passe par des interfaces, et la scène décide comment le montrer.

**Tests.** Plus de 1 300 tests automatisés, sur les règles et sur l'intégration avec Unreal. Avant une livraison, une cinquantaine de scénarios sont aussi joués automatiquement dans le jeu.

**Hasard maîtrisé.** L'ordre des pistes de la cassette et les valeurs du générateur changent d'une partie à l'autre. Le tirage passe par une interface, donc les tests le fixent.

## Ma contribution

- Le concept, le scénario, les mécaniques, les énigmes et le plan du niveau.
- L'architecture, les choix techniques et la revue du code.
- La direction visuelle et les objets 3D, refaits dans Blender pour un décor de bureau de 1993.
- La conception et l'orchestration d'agents IA spécialisés (code, tests, modélisation 3D, audio), avec cahiers des charges, branches Git isolées et critères d'acceptation.
- Une quinzaine de versions jouables, améliorées après des essais avec des joueurs.

## Technologies

Unreal Engine 5.9, C++, Blender, MetaHuman, Git LFS.

---

Samy Mouchrek · [Portfolio](https://samy623.github.io) · [LinkedIn](https://www.linkedin.com/in/samymouchrek/)
