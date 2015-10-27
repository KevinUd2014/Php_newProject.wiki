Mitt project,

Jag håller på att jobba på ett quiz spel på webben med olika frågor det består av ett visst antal förprogrammerade quiz spel och man ska även som användare kunna skapa egan quiz som man senare kan spela eller dela med sin vänner. 

[Min sida](http://amilund.se/QuizGameProject/)

Visionen:

Jag vill skapa ett spel som alla personer i alla åldrar kan spela och dela med sina kompisar, min idé är att göra ett enkelt interface. Där man ser direkt vad man ska börja med i detta fall vill man skapa ett quiz eller bara spela ett färdigt quiz? det ska gå¨snabbt att starta ett quiz och det ska även gå relativt snabbt att skapa ett eget quiz. Jag kommer använda mig av något enkelt sätt att spara alla dessa quiz t.ex. json eller serialize, jag har haft databas i tankarna men då jag jobbat en del tidigare med det i de andra uppgifterna så tänkte jag testa på någon av dessa andra sätt att spara ner data på.

Test cases:

Att öppna ett spel:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **välj ett quiz**
* **Spela**

Färdigställ ett quiz:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **Välj ett quiz i listan eller ta "Random quiz"**
* **Svara på alla frågor**
* **Tryck på Submit**
* **Se dina rätta och fel svar**

Spela ett random quiz:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **Tryck på "Create a quiz"**
* **Fyll i namn, och description**
* **Tryck på knappen "Add question"**
* **Fyll i frågans namn**
* **Lägg till option via "Add option"**
* **Skapa quizet via "Create quiz" knappen**

Testa posta ett quiz utan namn:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **Tryck på "Create a quiz"**
* **Fyll i description**
* **Tryck på knappen "Add question"**
* **Fyll i frågans namn**
* **Lägg till option via "Add option"**
* **Skapa quizet via "Create quiz" knappen**

#### Felmeddelande ska nu visas

Testa att posta utan några frågor:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **Tryck på "Create a quiz"**
* **Fyll i namn, och description**
* **Tryck på knappen "Add question"**
* **Fyll i frågans namn**
* **Skapa quizet via "Create quiz" knappen**

####Felmeddelande ska nu visas

Resultatet: 

Jag är nu klar med mitt projekt så långt jag kan under den tid som vi har fått tilld det, jag har skapat ett väldigt enkelt interface för mitt quiz där man direkt ser alla quiz som är möjliga men även en knapp som slumpar fram quiz ifrån listan. Man kan även lätt skapa ett eget quiz