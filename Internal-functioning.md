# Lexer
*Le lexer a pour objectif de s'assurer de la comformité de chaque instruction. Ainsi, il va véfier si chaque mot du script est reconnu par le langage. Son deuxième objectif est de formater les instructions pour préparer l'étape suivante du compilateur : le **parser**.*

## Spécificité
Ce langage a pour spécificité qu'il n'aura pour chaque ligne qu'une seule instruction et que certaines instruction font référence à une ligne.  
Cette spécificité n'impacte pas vraiment la première fonction du lexer, cependant elle impacte la manière dont il faudra traiter le parser. Pour préparer cette étape et du fait de cette spécificité, il est intéressant de labelliser chaque instruction par un type. Cela permettra au parser de savoir simplement si une instruction fait référence à une autre de manière cohérente.  

### Type d'instruction

On parle de type d'une instruction pour décrire le rôle de l'instruction. Ces types sont au nombre de 4 :  
 - **str :** Pour la déclaration de variable de texte;  
 - **integer :** Pour la déclaration de variable d'entier;  
 - **instruct :** Pour les instructions qui ne manipule pas de données particulières comme `jump`;  
 - **empty :** Pour les retours à la ligne sans texte ou les commentaires.  

| Instruction| Type |  
| :-- | :-: |  
| `add` | *instruct* |  
| `call` | *instruct* |  
| `int` | *integer* |  
| `jump` | *instruct* |  
| `jumpeq` | *instruct* |  
| `jumpne` | *instruct* |  
| `movei` | *instruct* |  
| `moves` | *instruct* |  
| `send` | *instruct* |  
| `sub` | *instruct* |  
| `str` | *str* |  
| `storei` | *instruct* |  
| `stores` | *instruct* |  
| `#` | *empty* |  
| ` ` | *empty* |  

## Objectif
À partir du premier mot clef d'une instruction, il est possible d'estimer son type et une idée des paramètres attendus. À la fin de son process, le lexer devra envoyer au parser un tableau, qui aura le même nombre de ligne que le script originel. Chaque ligne contiendra plusieurs colonnes :  
 - `instruct_type` (*string*) qui représente le type de l'instruction;  
 - `forefront` (*string*) qui contiendra le premier mot clef de l'instruction. Celui qui permet d'estimer tout le reste de la ligne;  
 - `param1_type` (*string*) qui représente  le type attendu du premier paramètre;  
 - `param1` (*string*) qui est le premier paramètre de l'instruction. Si celui-ci est vide, il sera remplacer par un string vide;  
 - `param2_type` (*string*) qui représente  le type attendu du deuxième paramètre;  
 - `param2` (*string*) qui est le deuxième paramètre de l'instruction. Si celui-ci est vide, il sera remplacer par un string vide.  

> Il est à noter que les commentaires sont remplacer par de simple retour à la ligne.  

### Type de paramètre

Les types de paramètre permettent au parser de savoir quel élément ils sont censé avoir pour chaque ligne. Il y a 8 types de paramètre : 
 - **integer :** pour une valeur d'un entier;  
 - **str :** pour une valeur de texte;  
 - **intpos :** pour un pointeur vers une ligne où une variable int est déclaré;
 - **strpos :** pour un pointeur vers une ligne où une variable string est déclaré;
 - **pos :** pour un pointeur vers une ligne, peu importe sa fonction;
 - **type :** quand on attend soit le terme "int" soit "string" (fonction `call`);
 - **null :** quand rien n'est attendu;  
 - **bothpos :** quand on attend soit un **strpos**, soit un **intpos** (fonction `send`).  

### L'envoie au Parser

pip + binaire  
colonne 1 -> 8 char max  
colonne 2 -> 6 char max   
colonne 3 -> 7 char max  
colonne 4 -> 5 char max
colonne 5 -> 3 char max  
colonne 6 -> 30 char max  

## Technologie

Le langage utilisé pour cette partie est le OCaml. Les raisons derrière ce choix sont : 
 - **Système de types puissant et sûr :** OCaml détecte beaucoup d’erreurs à la compilation, ce qui fiabilise l’implémentation du lexer.
 - **Performance élevée :** langage compilé avec une exécution rapide, adapté au traitement intensif de texte.
 - **Pattern matching expressif :** simplifie l’écriture claire et concise des règles de reconnaissance.
 - **Écosystème orienté compilation :** OCaml est largement utilisé pour les compilateurs.

# Parser

*Le parser a pour objectif de*

# Communication entre le lexer et le parser