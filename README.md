# Lima_Setcheme_Djahou_Pernel_Halima_Quadry
Projet Java : Organisation des chambres pour un voyage de groupe

## Membres du groupe

- LIMA SETCHEME
- TINMITONDE PERNEL
- HALIMA QUADRY

## Présentation 

Le programme organise l'affectation de chambres à un groupe. Chaque personne classe toutes les chambres par ordre de préférence et certaines paires de personnes entretiennent une relation d'antipathie. Une personne est jalouse lorsqu'au moins une personne qu'elle déteste reçoit une chambre qu'elle préfère à la sienne. Le coût d'une affectation est le nombre de personnes jalouses, chaque personne étant comptée une seule fois.

Cette deuxième partie ajoute l'import d'un groupe depuis un fichier texte, une recherche automatique d'affectation et l'enregistrement de la solution. Le mode de saisie manuelle de la première partie reste disponible.

## Fonctionnalités

- Mode manuel conservé : lancer le programme sans argument pour saisir les participants, les relations et les préférences dans le terminal.
- Mode fichier : charger le groupe depuis un fichier donné en argument de la ligne de commande.
- Noms de personnes et de chambres alphanumériques, sans limite de 26 personnes imposée par le modèle du mode fichier.
- Vérification de l'ordre des définitions, de la syntaxe, des points finaux, des paramètres, des doublons, des références inconnues, de l'égalité du nombre de personnes et de chambres et de l'exhaustivité des préférences.
- Signalement des erreurs de fichier avec le numéro de ligne concerné.
- Menu du mode fichier comportant exactement les quatre options demandées.
- Affichage de l'affectation et de son coût.
- Recherche automatique d'une affectation de coût inférieur ou égal à l'affectation naïve.
- Sauvegarde des données du groupe, des préférences et de l'affectation au format demandé.
- Gestion des réponses de menu non numériques ou hors choix.

## Format du fichier d'entrée

Les instructions doivent être regroupées dans cet ordre : personnes, chambres, relations d'antipathie, préférences. Les identifiants sont composés de lettres ou de chiffres. Les lignes vides sont ignorées.

```text
personne(Alice).
personne(Bob).
personne(Chloe2).
chambre(suiteA).
chambre(c2).
chambre(room3).
deteste(Alice,Bob).
preferences(Alice,suiteA,c2,room3).
preferences(Bob,c2,suiteA,room3).
preferences(Chloe2,room3,c2,suiteA).
```

Une relation `deteste(Alice,Bob).` est symétrique. Chaque personne doit avoir exactement une ligne `preferences`, qui contient son nom suivi de toutes les chambres, chacune une seule fois et dans l'ordre de préférence. Le nombre de personnes doit être égal au nombre de chambres.

## Organisation du code

```text
NomsDuGroupe_Projet_PAA/
├── README.md                          
├── src/
│   ├── app/
│   │   ├── Main.java                  
│   │   └── MainGraphique.java         
│   ├── modele/
│   │   ├── Chambre.java               
│   │   ├── Personne.java              
│   │   ├── Groupe.java                
│   │   └── Affectation.java           
│   ├── algorithme/
│   │   ├── Solveur.java               
│   │   ├── AlgoNaif.java              
│   │   ├── AlgoAmeliore.java          
│   │   └── AlgoExact.java             
│   ├── fichier/
│   │   ├── FormatFichierException.java  
│   │   ├── LecteurFichier.java          
│   │   └── SauvegardeFichier.java       
│   └── ui/
│       ├── Saisie.java                
│       ├── Affichage.java             
│       ├── MenuManuel.java            
│       ├── MenuFichier.java           
│       └── gui/
│           ├── FenetrePrincipale.java   
│           └── PanneauAffectation.java  
├── test/
│   ├── modele/
│   │   ├── Exemples.java              
│   │   ├── PersonneTest.java          
│   │   ├── GroupeTest.java            
│   │   └── AffectationTest.java       
│   ├── algorithme/
│   │   ├── AlgoNaifTest.java          
│   │   ├── AlgoAmelioreTest.java      
│   │   └── AlgoExactTest.java         
│   ├── fichier/
│   │   ├── LecteurFichierTest.java    
│   │   └── SauvegardeFichierTest.java 
│   └── ui/
│       └── SaisieTest.java            
└── exemples/
    ├── valides/                       
    └── erreurs/                       
```

- `Personne` stocke l'identifiant et le classement des chambres.
- `Groupe` conserve les personnes, les noms de chambres, les correspondances entre noms et indices internes ainsi que le graphe non orienté des antipathies.
- `Affectation` associe chaque personne à une chambre, calcule la jalousie et le coût, et permet les échanges.
- `Main` choisit le mode de fonctionnement selon la présence d'un argument et gère les menus.
- `ParseurGroupe` lit et valide le fichier d'entrée ; `ErreurFichierException` transporte le numéro de ligne fautive.
- `RechercheSolution` applique une recherche locale avec plusieurs départs et un refroidissement progressif.
- `Sauvegarde` écrit le groupe et l'affectation au format demandé.

## Choix de conception

Les quatre classes de la première partie sont conservées. Les tableaux d'entiers restent utilisés pour les préférences et les rangs : chaque chambre possède un indice interne de 1 à n. Comme les noms des chambres sont maintenant libres, `Groupe` maintient deux correspondances entre le nom d'une chambre et son indice. Cela permet de garder les comparaisons de préférences en temps constant sans imposer des numéros visibles à l'utilisateur.

Les relations sont stockées sous forme de listes d'adjacence symétriques dans une table de hachage. Les personnes sont également retrouvées par leur nom grâce à une table de hachage. Les collections internes ne sont pas directement modifiables depuis l'extérieur et les tableaux de préférences sont copiés à l'entrée et à la sortie.

Le parseur, l'algorithme de recherche et la sauvegarde sont séparés de `Main` afin que la classe principale reste consacrée à l'interaction avec l'utilisateur.

## Algorithme de résolution automatique

La recherche commence par calculer l'affectation naïve, qui constitue une solution de référence. Elle effectue ensuite plusieurs départs : le premier part de cette solution et les suivants commencent par des permutations aléatoires des chambres.

À chaque tentative, deux personnes distinctes sont choisies et leurs chambres sont échangées. Si le coût diminue ou reste identique, l'échange est conservé. Si le coût augmente, il peut être accepté avec une probabilité qui diminue au fil des tentatives. Ce refroidissement progressif permet parfois de sortir d'un minimum local. La meilleure affectation rencontrée au cours de tous les départs est conservée.

L'algorithme est heuristique : il ne garantit pas de trouver l'optimum global. En revanche, la solution renvoyée n'est jamais plus coûteuse que l'affectation naïve, car celle-ci est conservée comme meilleure solution initiale. Le nombre de départs est fixé à 5 et le nombre de tentatives par départ est `min(3000, max(300, 20 × n))`.

## Complexités principales

On note `n` le nombre de personnes et de chambres, `m` le nombre de relations d'antipathie et `L` la taille totale du fichier. Les accès aux tables de hachage sont considérés en temps moyen constant.

| Opération | Complexité temporelle | Remarque |
|---|---:|---|
| Recherche d'une personne ou d'une chambre par son nom | O(1) en moyenne | Table de hachage |
| Comparaison de deux chambres pour une personne | O(1) | Tableau des rangs |
| Validation d'un classement | O(n) | Parcours et tableau de booléens |
| Ajout d'une relation | O(d) | Recherche dans la liste d'adjacence, d degré du sommet |
| Affectation naïve | O(n²) | Chaque personne peut parcourir son classement |
| Échange de deux chambres | O(1) en moyenne | Deux accès à la table d'affectation |
| Calcul du coût | O(n + m) | Chaque personne et chaque arête sont examinées au plus un nombre constant de fois |
| Lecture et validation du fichier | O(L + n² + m) | Lecture des lignes, classements et relations |
| Une tentative de recherche locale | O(n + m) | Échange puis recalcul complet du coût |
| Recherche automatique | O(R × K × (n + m)) | R = 5 départs ; K = nombre de tentatives par départ |
| Sauvegarde | O(n + m + n²) | Les n² termes correspondent aux préférences de toutes les personnes |

Le stockage des préférences occupe O(n²), celui du graphe O(n + m) et celui de l'affectation O(n). Le fichier de sauvegarde contient O(n² + m) informations, puisque chaque personne doit y écrire son classement complet.

## Classe principale

La classe à exécuter est `projet_PT1.Main`. Elle contient la méthode `public static void main(String[] args)` et choisit le mode manuel ou le mode fichier selon les arguments reçus.

## Compilation et exécution

Prérequis : JDK 17 ou version ultérieure. Le projet n'utilise aucune bibliothèque externe. Depuis le dossier racine du projet :

```sh
mkdir -p bin
javac --release 17 -encoding UTF-8 -d bin src/module-info.java src/projet_PT1/*.java
```

Mode fichier :

```sh
java --module-path bin --module paa.projet.chambres/projet_PT1.Main exemples/groupe-exemple.txt
```

Mode manuel de la première partie :

```sh
java --module-path bin --module paa.projet.chambres/projet_PT1.Main
```

Création et exécution d'un JAR :

```sh
jar --create --file PAA_Projet_Partie2.jar --main-class projet_PT1.Main -C bin .
java -jar PAA_Projet_Partie2.jar exemples/groupe-exemple.txt
```

Dans Eclipse, importer le dossier comme projet existant (« Existing Projects into Workspace »), puis lancer `projet_PT1.Main` comme application Java. Le projet est configuré pour Java 17.

## Menu du mode fichier

```text
1) Afficher l'affectation actuelle
2) Résolution automatique
3) Sauvegarder la solution actuelle
4) Fin
```

L'option 1 affiche les chambres et le coût. L'option 2 lance la recherche automatique et affiche la meilleure solution trouvée. L'option 3 demande un chemin de destination et écrit les définitions du groupe, les préférences puis les lignes `affectation(personne,chambre).`. L'option 4 termine le programme.

Le sujet ne demande pas de relire le fichier de sauvegarde pour reconstruire simultanément le groupe et son affectation ; le programme ne traite donc pas les lignes `affectation(...)` comme des instructions d'entrée.

## Tests

Les tests sont des programmes Java autonomes et n'utilisent aucune dépendance externe. Après compilation des sources dans `bin`, lancer :

```sh
mkdir -p bin-tests
javac --release 17 -encoding UTF-8 -cp bin -d bin-tests tests/TestsProjet.java tests/TestsPartie2.java
java -cp bin:bin-tests TestsProjet
java -cp bin:bin-tests TestsPartie2
```

`TestsProjet` couvre les comportements de la première partie. `TestsPartie2` vérifie l'import de noms libres, les relations et préférences, la recherche automatique, la sauvegarde et plusieurs erreurs de format avec leur numéro de ligne. Sous Windows, remplacer le séparateur `:` du classpath par `;`.

## État des fonctionnalités et limites

Les fonctionnalités demandées dans la partie 2 sont implémentées : lecture et validation du fichier, menu à quatre options, affichage du coût, recherche automatique, sauvegarde et gestion des erreurs de saisie et de fichier. Aucun des éléments obligatoires de l'énoncé n'est identifié comme manquant dans cette version.

La recherche automatique est probabiliste et ne garantit pas l'optimum global. Le programme conserve la meilleure solution rencontrée et ne dégrade pas la solution naïve. Le sujet ne demande pas de relire le fichier de sauvegarde pour reconstruire le groupe et son affectation ; les lignes `affectation(...)` sont donc écrites mais ne sont pas interprétées par le parseur d'entrée.
