---
marp: true
theme: gaia
style: |
  :root {
    font-size: 1.9em;
  }
---

# **Notre Architecture Actuelle : Constats et Défis**

| Points Clé | Description |
| :--- | :--- |
| **Complexité Croissante** | Notre base de code est devenue difficile à maintenir et à faire évoluer. |
| **Forte Dépendance** | Les différentes parties de l'application sont trop liées entre elles. |
| **Difficultés de Test** | Il est compliqué d'écrire des tests automatisés fiables. |
| **Vision à Long Terme** | L'architecture actuelle freine notre capacité à innover. |

---

# **La Solution : La Clean Architecture**

![bg 100% right](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

Une approche qui organise le code en couches claires et indépendantes.

**Le Principe Fondamental : L'Inversion des Dépendances**

1.  **Le Cœur Métier (Entités)**
2.  **Les Cas d'Usage (Use Cases)**
3.  **Les Adaptateurs**
4.  **L'Infrastructure**

**La règle d'or :** Les dépendances vont toujours de l'extérieur vers l'intérieur.

---

# **Pourquoi ce changement ? Les bénéfices pour nous**

| Bénéfice | Impact Concret pour Nous |
| :--- | :--- |
| **Maintenance Simplifiée** | Code plus facile à lire, à comprendre et à modifier. |
| **Évolutivité Accrue** | Ajouter ou modifier une fonctionnalité devient plus rapide et plus sûr. |
| **Indépendance Technologique** | Nous pourrons changer une BDD ou un framework sans tout réécrire. |
| **Tests Facilités** | La logique métier peut être testée de manière isolée. |
| **Collaboration Améliorée** | Moins de risques de conflits lors du développement en parallèle. |

---

# **Concrètement dans l'AICS**

## La démarche

Nous avons choisi d'initier la démarche sur le module le plus simple : **les transcripts**.

:point_right: [La PR](https://github.com/adeo/ccdp-dam-ai-content-studio-api/pull/62)

## La suite

Terminer l'implémentation dans les autres modules pendant un sprint technique.
