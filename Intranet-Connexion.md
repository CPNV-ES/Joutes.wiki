# Intranet Connection
 Cette page est dédiée au fonctionnement de la récupération de données de l'intranet (Classes, élèves, etc).
___
### `fetchClassesFromIntranet`
Cette méthode permet de faire une requête sur l'api de l'intranet pour recevoir les classes et les élèves.
```php 
public static function fetchClassesFromIntranet()
    {
        $location = settings('CLASSES_ORIGIN_NAME');
        $requiredClasses = explode(',',settings('CLASSES_REQUIRED'));
        $data = "classes.json";
        $params = ['alter[include]' => 'students'];
        $classes_array = IntranetConnection::fetchDataFromIntranet($location, $data, $params);
```
Cette partie s'occupe de récupération de données de l'intranet dans un format brut.
```php
foreach ($classes_array as $class) {
            //check if the class already exists
            $exists = false;
            //check if the user already exists
            foreach (SchoolClass::all() as $schoolClass) {

                if ($schoolClass->name === $class->name) {
                    $exists = true;
                    $schoolClass_id = $schoolClass->id;
                }
            }
            if (!$exists) {
                $classesIntranet[$class->name] = [
                    "name"     => $class->name,
                    "year"     => explode(' ', $class->moment->link->name)[1],
                    "holder"   => isset($class->master->link->name) ? $class->master->link->name : '',
                    "delegate" => isset($class->representative->link->name) ? $class->representative->link->name : '',
                ];

                //create the class
                $schoolClass_id = SchoolClass::create($classesIntranet[$class->name])->id;
            }else{
                //update the class
                $schoolClassUpdate = SchoolClass::find($schoolClass_id);
                $schoolClassUpdate->year = explode(' ', $class->moment->link->name)[1];
                $schoolClassUpdate->holder = isset($class->master->link->name) ? $class->master->link->name : '';
                $schoolClassUpdate->delegate = isset($class->representative->link->name) ? $class->representative->link->name : '';
                $schoolClassUpdate->updated_at = now();
                $schoolClassUpdate->save();
            }

            $required = in_array($class->name, $requiredClasses);
//[.......]
        }
        return $classesIntranet;
    }
```
Cette partie s'occupe de traiter les classes, les mettre à jour ou les créer.
```php
foreach ($class->students as $student) {

                $exists = false;
                //check if the user already exists
                foreach (User::all() as $user) {
                    if ($user->email === $student->email) {
                        $exists = true;
                    }
                }

                if (!$exists) {
                    User::create([
                        'email'      => $student->email,
                        'first_name' => $student->firstname,
                        'last_name'  => $student->lastname,
                        'required'   => $required ? 1 : 0,
                        'role_id'    => 3,
                        'class_id'   => $schoolClass_id,
                    ]);
                }else{
                    $userUpdate = User::where('email', $student->email)->first();
                    $userUpdate->first_name = $student->firstname;
                    $userUpdate->last_name = $student->lastname;
                    $userUpdate->required = $required ? 1 : 0;
                    $userUpdate->class_id = $schoolClass_id;
                    $userUpdate->updated_at = now();
                    $userUpdate->save();
                }
                //delete the student from the array
                unset($student);
            }
```
Cette partie s'occupe de traiter les élèves, les mettre à jour ou les créer ainsi que de vérifier si leur présence est requise pour les joutes.
```php
```
Définition des paramètres :

 `$location` = Le lieu de provenance des données (lausanne, payerne, sainte-croix, yverdon)  
 `$data` = Le nom du fichier qui contient les valeurs sur l'intranet dans ce cas : classe.json  
 `$params` = Des paramètres supplémentaires, dans ce cas, les élèves inclu dans les classes.  
___
### `fetchDataFromIntranet`
Pour que l'intranet accèpte les requêtes, il faut s'authentifier avec une clé et une signature et avoir les paramètre à la suite, en suivant un mode clé valeur.


``` php
public static function fetchDataFromIntranet($location, $data, $params){
        $params_string = "";
        foreach($params as $key => $val) {
            $params_string = $params_string . "" . $key . "=" . $val . "&";
        }
        $url = "http://intranet.cpnv.ch/".$location."/".$data."?".$params_string."api_key=";
        $connection = curl_init();
        curl_setopt_array($connection, [
            CURLOPT_URL => $url . getenv('API_KEY') . "&signature=" . self::generateSignature($params),
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_TIMEOUT => 30,
            CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
            CURLOPT_CUSTOMREQUEST => "GET",
            CURLOPT_HTTPHEADER => [
                "cache-control: no-cache"
            ],
        ]);
        return json_decode(curl_exec($connection), false);
    }
```
Les requêtes sont faites avec CURL.
Voici un exemple d'une url pour les connexions sur l'intranet : `http://intranet.cpnv.ch/sainte-croix/classes.json?alter[include]=students&api_key=joutes&signature=abcdefghijklmnopqrstuvwxyz123456789`
___
### `generateSignature`
Cette méthode est utilisée pour créer la signature pour s'authentifier auprès de l'api:

``` php
public static function generateSignature(Array $params)
    {
        $params["api_key"] = env('API_KEY');
        ksort($params);
        $request_params = "";
        foreach ($params as $key => $val){ $request_params = $request_params . $key . $val; }
        $signature = md5($request_params . env('API_SECRET'));
        return $signature;
    }
```
Définition des paramètres :
`$request_params` = La concaténation des paramètres de la requête, avec la clé et la valeur.
`$signature` = La génération de la signature, la concaténation hashée en md5 des paramètres de la requète et l'api_secret. 

