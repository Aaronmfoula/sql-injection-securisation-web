# Injection SQL et sécurisation d'une application web

TP de cybersécurité portant sur l'exploitation d'une vulnérabilité d'injection SQL (SQLi) et sa correction.

## Objectif

Démontrer, dans un environnement contrôlé, comment une application web mal sécurisée peut être compromise via une injection SQL, puis mettre en œuvre la correction adaptée (requêtes préparées) pour neutraliser la faille.

## Démarche

1. Mise en place d'une application web vulnérable (formulaire de connexion construisant ses requêtes SQL par concaténation)
2. Exploitation : contournement d'authentification (`' OR '1'='1' --`)
3. Exploitation : extraction de données via injection `UNION SELECT`
4. Exploitation : modification de données via requêtes empilées
5. Correction : migration vers des requêtes préparées (prepared statements)
6. Bonnes pratiques complémentaires (moindre privilège, validation des entrées, WAF, audit)

## Contenu

| Fichier | Description |
|---|---|
| `TP_SQLi.md` | Document complet du TP : contexte, exploitation pas à pas, correction et bonnes pratiques |

## Technologies

PHP, MySQL

## Auteur

Aaron Mfoula Mbome — [aaronmfoula.fr](https://aaronmfoula.fr)
