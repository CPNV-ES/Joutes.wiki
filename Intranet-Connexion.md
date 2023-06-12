Cette page est dédiée au fonctionnement de la récupération de données de l'intranet (Classes, élèves, etc).

Grâce à cette fonction les classes avec les élèves sont reçu de la part de l'api de l'intranet.
```php 
public static function fetchClassesFromIntranet()
    {
        $location = settings('CLASSES_ORIGIN_NAME');
        $requiredClasses = explode(',',settings('CLASSES_REQUIRED'));
        $data = "classes.json";
        $params = ['alter[include]' => 'students'];
        $classes_array = IntranetConnection::fetchDataFromIntranet($location, $data, $params);

```
La méthode provenant du model IntranetConnection est utlisiée. 
Les paramètres sont :
``` php
 $location; //Le lieu de provenance des données (lausanne, payerne, sainte-croix, yverdon)
 $data; //Le nom du fichier qui contient les valeurs sur l'intratet dans ce cas : classe.json
 $params; //Des paramètres supplémentaire, dans ce cas, les élèves inclu dans les classes.
```

Pour fonctionner, une clé d'api est nécessaire, elle n'est pas stockée en dur dans le .env mais générée à partir d'une clé API_KEY grâce à la fonction `md5` ce qui retourne le secret, il sera également nécessaire d'avoir la clé d'api