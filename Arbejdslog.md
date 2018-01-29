# Arbejdslog

Vi startede med at gennemgå hvad Almas havde lavet, og besluttede os så, efter nogen overvejelse, at prøve at lave et Labyrint spil (MazeRunner).
 
### 26/01
Først importerede vi, Alma's FXGL pakke, som modul. Så lavede vi et vindue i Main, som vi kalder LabyrintSpilApp. 
Heri importerede vi så alle hans packages i vores LabyrintSpilApp og extended denne med GameApplication.

### 27/01
Erik lavede en fin spiller i form af en kugle, der bevæger sig helt fint, ikke for hurtigt - med 2 pixels pr gang.

### 28/01
Så satte vi en bevægelsestæller ind, mest for at prøve det, samt for denne evt. kan være en konkurrence parameter, senere.
Gjorde klar til textures og audio; src\assets\textures og src\assets\audio. Erik prøver at lave en labyrint med et traditionelt image png imedens jeg fortsætter med en MazeMaker....

### 29/01
Erik lavede tæller navnet om til skridttæller! Helt fint!.
Niels prøver fortsat at lave en MazeMaker løsning, så spilleren kan lave sine egne labyrinter.... Det er nemmere sagt end gjort....  
Niels prøvede med en alm java fx for at se om der ikke var en pane med regneark, men det var der ikke... Opgav.  
Så prøvede Niels at lave en array2d og det lykkes, men er ikke løsningen...   
Niels har en forestilling om at den nemmeste/mest elegante måde at lave en "vandtæt" wall til vores labyrint er ved at bruge Boolean true/false... Hmm... Det ser ud til at der er en metode i main hvor man i IntelliJ kan indsætte JFrames....   
Erik har lavet en tekst oppe i hjørnet hvor der står "Level 1", som kan bruges til at indikerer hvilken level man er på.  
Erik har lavet en klasse til vores initSettings, så man har dem i InitSettings klassen og kan ændre dem der.    
Erik har prøvet at opdele nogen af de andre ting i klasser også, men det kunne ikke rigtig gøres fordi nogen af de andre ting brugte hinandens objekter så de bliver i LabyrintSpilApp klassen for nu.
 



