# Lexer
*Le lexer a pour objectif de s'assurer de la comformité de chaque instruction. Ainsi, il va véfier si chaque mot du script est reconnu par le langage. Son deuxième objectif est de formater les instructions pour préparer l'étape suivante du compilateur : le **parser**.*

## Spécificité
Ce langage a pour spécificité qu'il n'aura pour chaque ligne qu'une seule instruction et que certaines instruction font référence à une ligne.  
Cette spécificité n'impacte pas vraiment la première fonction du lexer, cependant elle impacte la manière dont il faudra traiter le parser. Pour préparer cette étape et du fait de cette spécificité, il est intéressant de labelliser chaque instruction par un type. Cela permettra au parser de savoir simplement si une instruction fait référence à une autre de manière cohérente.  

## Type d'instruction

On parle de type d'une instruction pour définir le type que celle-ci manipule. Ces types sont au nombre de 5 :  
 - **str :** Pour la déclaration de variable de texte. 
 - **integer :** Pour la déclaration de variable d'entier.  
 - **both :** Pour les instructions qui ne manipule pas de données particulières comme `jump`.
 - **empty :** Pour les retours à la ligne sans texte ou les commentaires.  
 - **all :** Type temporaire pour les instructions nécessitant une recherche plus en profondeur pour trouver leur type. Dans ce cas, le type sera déterminé par le **parser**.  

> Inclure tableau des instructions avec leur type.

## Objectif
Pour certaines instruction, il est possible très rapidement d'établir qu'elle est le type d'une instruction (déclaration de variable, addition, etc...), pour d'autre il est plus dure (`call`, `send`, etc...). Dans le cadre dur lexer, on se contentera de labelliser uniquement les instructions simples.


# Parser

*Le parser a pour objectif de*