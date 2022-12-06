# Extensions de types via mixins
La librairie met à disposition un ensemble de méthode simplifiant l'utilisation du C#

## Enlever les accents
Il est parfois nécessaire d'enlever toute sorte de diacritique d'une chaîne de charactères, pour cela il existe la méthode `RemoveDiacritics()`:

```c#
string str1 = "chaîne accentuée";
string str2 = str1.RemoveDiacritics(); // => "chaine accentuee"
```

## Joindre un IEnumerable
La syntaxe par défaut de `Join` est assez barbante est assez difficile à relire, c'est pourquoi la méthode suivante a été ajoutée:

```c#
List<string> liste = new List() { "apple", "banana", "orange" };
string str1 = liste.Join(',');  // au lieu de string.Join(',', liste);
string str2 = liste.Join(", "); // on peut aussi utiliser une chaîne
```

## Convertir une SqlCommand en String
Pour pouvoir afficher une requête SQL, il est nécessaire de la convertir dans un format affichable tel qu'une chaîne de charactères;

```c#
SqlCommand req = new SqlCommand("SELECT * FROM APPLE WHERE ID = @id");
req.Parameters.AddWithValue("@id", 1234);

string output = req.SqlCommandAsString(); // => "SELECT * FROM APPLE WHERE ID = 1234"
```

## Convertir une DataTable en List<T>
Utilisée pour la gestion des requêtes SQL, cette méthode permet de convertir une `DataTable` en `List<T>`

```c#
DataTable dt = new DataTable();
dt.Columns.Add("Name");

DataRow row1 = dt.NewRow(); row1["Name"] = "ravi"; dt.Rows.Add(row1);
DataRow row2 = dt.NewRow(); row3["Name"] = "ravi"; dt.Rows.Add(row2);
DataRow row3 = dt.NewRow(); row3["Name"] = "ravi"; dt.Rows.Add(row3);

// List<T> liste = dt.ConvertToList<T>()
List<string> liste = dt.ConvertToList<string>();
```

- `T` peut être une classe : chaque propriétés de la classe doit être publique et avoir les accesseurs de base `get` et `set`.
- `T` peut être un type "simple" : `string`, `int`, `decimal`, `bool`, `double` ou `DateTime`.
  - **Un type "simple" doit uniquement être utilisé si la requête ne retourne qu'une seule colonne**.
