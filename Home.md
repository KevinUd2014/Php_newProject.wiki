Mitt projekt,

Jag håller på att jobba på ett quiz spel på webben med olika frågor det består av ett visst antal förprogrammerade quiz spel och man ska även som användare kunna skapa egan quiz som man senare kan spela eller dela med sin vänner. 

[Min sida](http://amilund.se/QuizGameProject/)

Visionen:

Jag vill skapa ett spel som alla personer i alla åldrar kan spela och dela med sina kompisar, min idé är att göra ett enkelt interface. Där man ser direkt vad man ska börja med, i vissa fall vill man kanske skapa ett quiz eller kanske bara spela ett färdigt quiz? Det ska gå snabbt att starta ett quiz och det ska även gå relativt snabbt att skapa ett eget quiz. Jag kommer använda mig av något enkelt sätt att spara alla dessa quiz t.ex. json eller serialize, jag har haft databas i tankarna men då jag jobbat en del tidigare med det i de andra uppgifterna så tänkte jag testa på någon av dessa andra sätt att spara ner data på. Jag vill att det ska vara snabbt att börja spela med andra ord oavsett vem det är som går in på sidan. Jag har också tankarna på att kanske implementera in login systemet vi gjort tidigare så man kan ha ett eget konto med de skapade quizen sen om man kanske vill göra ett private quiz eller liknande så kan man göra det.

Krav:

* man ska kunna öppna och spela ett quiz
* man ska få se vilka svar som man hade rätt på och vilka svar som var fel
* man ska kunna skapa ett quiz med egna frågor och svar
* det ska vara enkelt att starta ett quiz
* det ska även vara enkelt att skapa ett quiz
* det skapade quizet ska gå att hitta i listan med quiz
* man ska kunna starta ett slumpmässigt quiz med en enkel knapp som slumpar bland alla quiz

Test cases:

Att öppna ett spel:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **välj ett quiz**
* **Spela**

status: fungerar!

Färdigställ ett quiz:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **Välj ett quiz i listan eller ta "Random quiz"**
* **Svara på alla frågor**
* **Tryck på Submit**
* **Se dina rätta och fel svar**

status: fungerar!

Spela ett random quiz:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **Tryck på "Create a quiz"**
* **Fyll i namn, och description**
* **Tryck på knappen "Add question"**
* **Fyll i frågans namn**
* **Lägg till option via "Add option"**
* **Skapa quizet via "Create quiz" knappen**

status: fungerar!

Testa posta ett quiz utan namn:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **Tryck på "Create a quiz"**
* **Fyll i description**
* **Tryck på knappen "Add question"**
* **Fyll i frågans namn**
* **Lägg till option via "Add option"**
* **Skapa quizet via "Create quiz" knappen**

#### Felmeddelande ska nu visas

status: fungerar!

Testa att posta utan några frågor:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **Tryck på "Create a quiz"**
* **Fyll i namn, och description**
* **Tryck på knappen "Add question"**
* **Fyll i frågans namn**
* **Skapa quizet via "Create quiz" knappen**

#### Felmeddelande ska nu visas

status: fungerar!

Testa att posta med taggar:

* **Gå in på: [Amilund.se](http://amilund.se/QuizGameProject/)**
* **Tryck på "Create a quiz"**
* **Fyll i namn, och description med taggar i valfri ex. "h2"**
* **Tryck på knappen "Add question"**
* **Fyll i frågans namn, valfrit med taggar "h2"**
* **Lägg till option via "Add option", valfrit med taggar "h2"**
* **Skapa quizet via "Create quiz" knappen**

####Felmeddelande ska nu visas att fälten innehåller taggar

status: fungerar!

Resultatet: 

Jag är nu klar med mitt projekt så långt jag kan under den tid som vi har fått tilld det, jag har skapat ett väldigt enkelt interface för mitt quiz där man direkt ser alla quiz som är möjliga men även en knapp som slumpar fram quiz ifrån listan. Man kan även lätt skapa ett eget quiz