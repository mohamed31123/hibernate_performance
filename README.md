# Hibernate Performance

Ce projet contient une série d'exercices et de démonstrations autour de l’optimisation des performances avec **Hibernate** et **JPA**.  
Il s’inscrit dans le cadre du cours suivi sur la plateforme MLIAEdu.

---

## 🎯 Objectifs
- Comprendre et mettre en œuvre le cache de second niveau.
- Expérimenter différentes stratégies de cache (READ_ONLY, READ_WRITE, etc.).
- Comparer EhCache et Infinispan.
- Utiliser des stratégies de préchargement (`JOIN FETCH`, `EntityGraph`).
- Mettre en place des benchmarks pour mesurer les performances.

---

## 📂 Structure du projet
- `src/main/java` : Code source des entités et services.
- `src/main/resources` : Fichiers de configuration (`hibernate.cfg.xml`, `ehcache.xml``).
- `src/test/java` : Tests unitaires et benchmarks.
- `pom.xml` : Dépendances Maven.

  
<img width="721" height="451" alt="Diagramme sans nom drawio (5)" src="https://github.com/user-attachments/assets/4a7cdeba-8286-4cfc-8b09-e68d70b9b1f8" />

---

## ⚙️ Prérequis
- **Java 17+**
- **Maven 3.8+**
- Base de données (PostgreSQL ou MySQL)
- Hibernate 6.x
- EhCache / Infinispan

---

## VIDEO DEMO : 



https://github.com/user-attachments/assets/7b237d25-d26b-4c56-ba1f-6b701b67221a




##  Conclusion  :

Ce TP permet de comprendre en profondeur les mécanismes d’optimisation des performances dans Hibernate et JPA.
À travers les exercices réalisés, l’étudiant apprend à :

Mettre en place et configurer le cache de second niveau pour réduire les accès à la base de données.

Expérimenter différentes stratégies de cache et analyser leur impact sur la cohérence et la rapidité des requêtes.

Comparer plusieurs solutions de cache comme EhCache et Infinispan, afin de choisir la plus adaptée selon le contexte applicatif.

Utiliser des techniques de préchargement (JOIN FETCH, EntityGraph) pour limiter le problème du N+1 select.

Concevoir des benchmarks afin de mesurer concrètement les gains de performance et identifier les meilleures pratiques.








## Auteur : 
###  EDDINARI MED
