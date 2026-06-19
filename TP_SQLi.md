# TP Cybersécurité — Injection SQL et sécurisation d'une application web

Aaron Mfoula Mbome

## Contexte

Ce TP a pour objectif d'illustrer concrètement le fonctionnement d'une attaque par **injection SQL (SQLi)** sur une application web vulnérable, d'en comprendre l'impact, puis de mettre en œuvre une correction robuste à l'aide de **requêtes préparées**.

L'environnement utilisé est une application web fictive de connexion (formulaire login/mot de passe) interrogeant une base de données utilisateurs, volontairement codée de façon non sécurisée pour les besoins de la démonstration.

## Objectifs pédagogiques

- Comprendre le mécanisme d'une injection SQL
- Identifier les points d'entrée vulnérables dans une application web
- Exploiter une faille pour contourner une authentification
- Extraire des données sensibles via une injection
- Corriger la vulnérabilité avec des requêtes préparées (prepared statements)
- Mettre en place des bonnes pratiques de défense en profondeur

## Étape 1 — Mise en place de l'environnement vulnérable

Application web simple en PHP/MySQL, avec une page de connexion construisant la requête SQL par simple concaténation de chaînes :

```php
<?php
$username = $_POST['username'];
$password = $_POST['password'];

$query = "SELECT * FROM users WHERE username = '$username' AND password = '$password'";
$result = mysqli_query($conn, $query);

if (mysqli_num_rows($result) > 0) {
    echo "Connexion réussie";
} else {
    echo "Identifiants incorrects";
}
?>
```

Cette construction de requête par concaténation directe est la source de la vulnérabilité : aucune donnée saisie par l'utilisateur n'est validée ni échappée avant d'être intégrée à la requête SQL.

## Étape 2 — Exploitation : contournement d'authentification

En saisissant dans le champ `username` :

```
' OR '1'='1' --
```

La requête générée devient :

```sql
SELECT * FROM users WHERE username = '' OR '1'='1' --' AND password = ''
```

La condition `'1'='1'` étant toujours vraie, et `--` commentant le reste de la requête (le contrôle du mot de passe), l'attaquant obtient un accès sans connaître aucun identifiant valide.

## Étape 3 — Exploitation : extraction de données via UNION

Sur un champ de recherche vulnérable (par exemple une recherche de produit), l'utilisation d'une injection de type `UNION SELECT` permet d'extraire des données d'autres tables :

```
' UNION SELECT username, password FROM users --
```

Cette technique nécessite de connaître (ou de déduire) le nombre de colonnes de la requête originale, généralement via une énumération par essais successifs (`ORDER BY 1`, `ORDER BY 2`, etc.).

## Étape 4 — Exploitation : modification de données

Une injection peut également permettre de modifier des données, par exemple via un champ mal protégé utilisé dans une requête `UPDATE` :

```
'; UPDATE users SET password = 'hacked' WHERE username = 'admin' --
```

Selon la configuration du serveur (support des requêtes empilées), cette injection peut permettre de modifier directement des enregistrements en base.

## Étape 5 — Correction : requêtes préparées

La correction consiste à séparer strictement la structure de la requête SQL des données fournies par l'utilisateur, via des **requêtes préparées (prepared statements)** :

```php
<?php
$username = $_POST['username'];
$password = $_POST['password'];

$stmt = $conn->prepare("SELECT * FROM users WHERE username = ? AND password = ?");
$stmt->bind_param("ss", $username, $password);
$stmt->execute();
$result = $stmt->get_result();

if ($result->num_rows > 0) {
    echo "Connexion réussie";
} else {
    echo "Identifiants incorrects";
}
?>
```

Avec cette approche, la valeur saisie par l'utilisateur est toujours traitée comme une donnée, jamais comme du code SQL exécutable — même une tentative d'injection comme `' OR '1'='1' --` est simplement comparée littéralement et échoue.

## Étape 6 — Bonnes pratiques complémentaires

Au-delà des requêtes préparées, plusieurs mesures renforcent la défense :

- **Principe du moindre privilège** : le compte de connexion à la base de données utilisé par l'application ne doit disposer que des droits strictement nécessaires (pas de `DROP`, `ALTER`, etc.)
- **Validation des entrées** : filtrage des formats attendus côté serveur (longueur, type, caractères autorisés)
- **Messages d'erreur génériques** : ne jamais exposer les détails techniques d'une erreur SQL à l'utilisateur final
- **WAF (Web Application Firewall)** : couche de protection supplémentaire pouvant détecter et bloquer des tentatives d'injection
- **Audit régulier** : tests d'intrusion et revue de code pour détecter les requêtes construites par concaténation

## Conclusion

Ce TP illustre qu'une vulnérabilité d'injection SQL, bien que simple à exploiter, peut avoir des conséquences graves : contournement d'authentification, extraction massive de données, voire modification ou suppression d'enregistrements. La correction par requêtes préparées constitue la mesure de protection la plus fiable et doit être considérée comme une pratique de base dans tout développement interagissant avec une base de données.
