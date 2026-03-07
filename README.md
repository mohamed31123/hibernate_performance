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
- `src/main/resources` : Fichiers de configuration (`hibernate.cfg.xml`, `ehcache.xml`, `infinispan.xml`).
- `src/test/java` : Tests unitaires et benchmarks.
- `pom.xml` : Dépendances Maven.

---

## ⚙️ Prérequis
- **Java 17+**
- **Maven 3.8+**
- Base de données (PostgreSQL ou MySQL)
- Hibernate 6.x
- EhCache / Infinispan

---

## 🚀 Installation
1. Cloner le dépôt :
   ```bash
   git clone https://github.com/mohamed31123/hibernate_performance.git
