# Lecture & Écriture dans la base de donnée
Pour exécuter une requête SQL sur les bases Petel/Landanger il faut utiliser les méthodes suivantes:
```csharp
// Sur la base Petel
Petel.Select();
Petel.Select<T>();
Petel.Execute();

// Sur la base Landanger
Landanger.Select();
Landanger.Select<T>();
Landanger.Execute();
```

- `.Select()` permet d'effectuer une opération de lecture sur la base (`SELECT`)
  - Retourne une DataTable mais peut être configurée pour retourne une `List<T>` d'éléments (cf. #Configuration → Type de retour)

- `.Execute()` permet d'effectuer des opérations de modifications sur la base (`DELETE`, `UPDATE`, `INSERT`, `...`)
  - Retourne le nombre de ligne affectée par la modification.

## Configuration
### Paramètres

```csharp
Petel.Select(string req, bool confidentiel = false)
Petel.Select(SqlCommand req, bool confidentiel = false)

Petel.Execute(string req, bool confidentiel = false)
Petel.Execute(SqlCommand req, bool confidentiel = false)
```

- `req`: de type `string` ou `SqlCommand`, il sagit de la requête SQL à exécuter.
- `confidentiel` : de type `bool` il est par défaut sur `false` et permet de cacher la requête à l'utilisateur lorsqu'une erreur survient.

### Type de retour
De base, `<>.Select()` retourne une `DataTable` mais la méthode peut être configurée pour retourner une `List<T>` d'éléments :  

#### Prérequis:
- `T` peut être une classe : chaque propriétés de la classe doit être publique et avoir les accesseurs de base `get` et `set`.
- `T` peut être un type "simple" : `string`, `int`, `decimal`, `bool`, `double` ou `DateTime`.
  - **Un type "simple" doit uniquement être utilisé si la requête ne retourne qu'une seule colonne**.

### Gestion des erreurs
Lorsqu'une requête est erronée, un `MessageBox` est affiché à l'utilisateur avec la stack trace de l'erreur ainsi que la requête avec les paramètres remplacés par leurs valeurs.

# Cas spécifiques
Dans certains cas, il peut être intéressant de récupérer certaines données sur une table, notamment:

## Récupération des colonnes
Il est possible de récupérer l'ensemble des colonnes d'une table via la méthode suivante: `<>.GetColumns(string table)`, cette dernière retourne une `List<string>` avec le nom de chaque colonne.

> **Note**  
> Cette méthode permet notamment de aisément dupliquer une ligne dans une table avec un `SELECT *` puis un `INSERT` avec l'ensemble des colonnes récupérées.
