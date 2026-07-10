## Specification
 - Type : Low level langage  
 - File extension : *.totu*  

## General particularity
In this programming langage, one line is use only for one instruction.  

All variable (except for the 3 global values) are declared in one line each, without a name. To call a variable in a function, you need to use a "*/*" followed by the number of the line where the variable was created.  
For example :  
```totu
int

storei /1 5
```  
> Here a variable of type *int* is created line 1. To use it in another instruction, we used "*/1*".

## List of function
In the table below, function are order by the alphabetic order. In the code example :  
 - *x* and *y* is a number of line where a variable is initiated  .
 - *{val}* is a value. It could be a number or a text, given the context.  

| Code | Parameter | Explanation |  
| :-- | :-: | :-- |  
| `add /x /y` | *int Address* | Addition of *x* and *y*, the result is save in the first variable |  
| `call {type}` | *int* or *string* | Ask a value to the user. The result is stored in *&* if the type is *int* else in *$* |  
| `int` | *Null* | *int* variable declaration |  
| `jump /x` | *int Address* | The execution go to the line stored in *x* |  
| `jumpeq /x /y` | *int Address* | Skip the next instruction if *x* and *y* are equals |  
| `jumpne /x /y` | *int Address* | Skip the next instruction if *x* and *y* are not equals |  
| `land` | *Null* | Landing point of a jump operation |  
| `movei /x /y` | both *int Address* | Copy the integer value stored in *x* to *y* |  
| `moves /x /y` | both *string Address* | Copy the string value stored in *x* to *y* |  
| `send /x` | *int* or *string Address* | Return the value of *x* without terminate the execution |  
| `sub /x /y` | *int Address* | Subtraction of *x* by *y*, the result is save in the first variable |  
| `str` | *Null* | *string* variable declaration |  
| `storei /x {val}`  | *int Address* | Set a variable of type *int* |  
| `stores /x "{val}"` | *string Address* | Set a variable of type *string* |  
| `# {commentaire}` | *Any* | Comment indicator. Comment are skip by the compilor. | 

## Global values
The list below show all global variables. Those variable exist in every *.totu* file and have precise utility. They are named differently, can only be modified by some specific function and they also have a default value.  

| Name | Type | Default value | Modification function | Utility definition |  
| :-- | :-: | :-: | :-- | :-- |  
| *&* | int | -1 | *call* | Take *int* values given at the launch of the programm or by the function *call* |  
| *$* | str | "*.*" | *call* | Take *string* values given at the launch of the programm or by the function *call* |  
| *PC* | int | 1 | *jump* / *jumpeq* / *jumpne* | Line of the instruction that is currently executed |  

## Futur Evolution

Functionnalities listed below are not planned to be implemented in the first working version of **Tortunix**, but they will surely be added to the following ones. This list is meant to give visibility on the futur of this programming langage.  

| Code | Explication |  
| :-- | :-- |  
| *params /x /y* | Created a list of 2 variables who can be used by the function *use* |  
| *use "{nom}" /x* | Allow to use a third-party function, which will be describe in a special separate file. Heren */x* can be a *void*, a variable or a *params* (explained above), depending on how many parameter the third-party function need. |  