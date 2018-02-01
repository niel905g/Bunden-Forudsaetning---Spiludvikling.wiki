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
 
Erik, så er det faktisk lykkes mig at lave en MazeMaker, der også er et mazespil.... Det er på ren fx og swing.. Så.... Jeg ved ikke om vi kan bruge det. Vi kunne evt. bruge bare MazeMaker delen til at lave flere niveauer og så få disse til at køre i Almas fxgl. Foruden vi nu vil have tid til virkelig at gøre spillet sjovt, med bomber, muderpools og tænke jeg, mulighed for at kunne "hoppe" et kvadrat over, ved tryk på hhv. en retnings knap samt spacebar for hoppet! Hvad syntes du om det?

Godt, som eksempel kan vi senere tage en beslutning om vi kan bruge noget af det.

### 30/01

Niels prøvede med texture tests, så vel som entities og intet fungerede. En image fil dækker vores player (kan nok overkommes med setVisible) men dette er ikke løsningen. Så prøvede Niels at lave flere entities af Wall hhv. vertikal og horizontal. Det er for tungt at bruge til at designe vores labyrint, så opgav det.

Niels kiggede på Almas platformer tutorial, og så at han lavede entities i små felter (vi kunne give dem collision conditioner også), og så gemme dem i en array2d, som så kan loopes frem! Eller noget i den retning... 

Så satte Niels en bib lyd på, der bibber hhv. ved key.F samt hver gang pixeltællern når 100+100 pixels. Niels tænke det kunne vi bruge senere ved at lægge endnu en kondition ind, 100 pixels og player er på et f.eks. rødt felt, så gir det bombelyd og spilleren "slås" tilbage til start... Eller noget i den retning... Det kan vi siden se på. Gjorde også klar i initSetting til når vi senere laver en Intro og Menu/vejledning... hvad ved jeg. Det er deactivated, så ingen skade, hvis vi ikke når det! 

Vi skal have løst labyrint problematikken nu. Det er det der holder os tilbage.

Erik startede med at lave en test væg som kunne bruges sammen med kollisioner, og lavede den sådan så spilleren ikke kan gå igennem væggen ved hjælp af if statements. Prøvede at finde ud af hvordan man kunne tegne labyrinten ved hjælp af rektangler, og fandt på en løsning ved at lave for loops der laver en masse rektangler i et område som gemmer dem i et 2D Entity array og så kan man bruge removeFromWorld metoden til at fjerne de rektangler som man ikke skal bruge for at lave en labyrint.

### 31/01

Vi snakkede med Andras til vejledningen og fandt ud af at der ikke var nogen nem løsning til at fjerne de rektangler vi ikke skulle bruge, for at tegne vejene i labyrinten. Niels har lavet en labyrint i en MazeMaker og sendt den til Erik. Erik har skrevet massere af kode til at fjerne de mange rektangler ved hjælp af nogen koordinater, lidt for loops og ellers ved at kalde på removeFromWorld metoden og lave en labyrint magen til den som Niels har lavet. Koden til at fjerne de mange rektangler er blevet lagt i sin egen metode så man kan kalde på den for at fjerne dem.

### 01/02

Niels forsøger ved hjælp af Andras forslag i MyMap at lette arbejdet med at fjerne rektangler. Det er nok lidt mindre arbejde at definere labyrintens koordinater i en loop først for derefter automatisk at fjerne rektanglerne, end det modsatte. Desværre skal vi stadig tegne labyrinten først og manuelt indskrive koordinaterne i array,en, så indtil vi har fundet en complet løsning fortsætter Erik med at skabe labyrinterne. Vi har jo en dead-line! Hov, den er helt gal! Jeg har lige fået en opringning fra kærsten på Møn og hun har givet mig et ultimatum (med computer forbud!) Jeg er nødtil at tage derned og tilbringe mindst en nat, ellers er det slut med god mad, hjemmelig hygge og rent vasketøj! Og det går jo ikke, jeg har ikke mer, rent tøj! :) Hun siger at jeg har kørt i 10 dage direkte og at det er mere end 14 dage siden vi sidst har ses. Så... Er i off mode indtil fredag aften evt. Lørdag. Sender dig 2 labyrinter mere nu. Fortsætter med at finde en løsning og tager også compuzen med, in case! Du sletter bare dette her, når du har læst det!
