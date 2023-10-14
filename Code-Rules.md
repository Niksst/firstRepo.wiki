## Programmierregel 1: Wenn man glaubt, ein Problem vollständig verstanden zu haben, gibt es immer
noch eine weitere Frage!
* Wurde alle möglichen Endscheidungsfälle vollständig besprochen
* herrscht ein gemeinsame verständnis von Fachbegriffen
* Sind alle möglichen Fehlerfälle betrachtet wurden (alles was schief gehen kann, wird irgendwann passiern)

## Programmierregel 2: Bevor die erste Code-Zeile entsteht, müssen Testfälle erstellt werden!
Ein Testfall besteht aus der Verwendung einer Funktion, einer Eingabe und einer erwarteten
Ausgabe (Test-Driven Development)

* Man kann ein großes Problem in kleinere Stücke runterbrechen
* Der Entwicklungsfortschritt kann besser verfolgt werden
* Bei späteren Code-Änderungen wird kann durch Ausführeung der Testfälle automatisch geprüft werden, ob es Breaking Changers gibt
 
## Programmierregel 3 Erstelle ein Glossar mit allen wichtigen Begriffen des Problembereichs, aus
dem auch hervorgeht, welche Beziehungen die Begriffe untereinander haben.
Fachklassendiagramm

## Programmierregel 11 Vermeide so weit wie möglich Fallunterscheidungen. 
Verwende stattdessen Spezialisierung von Funktionen.

## Programmierregel 12 Fehlersituationen (Ausnahmen) müssen mit aussagekräftigen Nachrichten versehen werden, so dass die Fehlerursache auf Eingaben in die Funktion selbst zurückzuführen ist

## Programmierregel 4 Ein Programmblock (z.B. eine Funktion) wird in einheitlicher Weise
kommentiert.

## Programmierregel 5 Die Notwendigkeit des Dokumentierens einer kleinen Menge von Programmanweisungen deutet darauf hin, den zu kommentierenden Block als separate Funktion bereitzustellen!

## Programmierregeln 5.1 Kommentare können lügen, Code nicht
Es sollte nicht nötig sein Kommentare innerhalb einer Funktion zu schreiben. Besser ist es klare Variablennamen zu vergeben
Bevor man Code mit menschlischer Sprache erklärt sollte man lieber den Code menschlischer schreiben.
Sinnvolle Code Kommentare:
 Code der aufgrund von Performance eine bestimmte Struktur hat
 Code der auf ein Mathematisches Prinzip oder Algorithmus verweißt


## Programmierregel 6 Anweisungsfolgen werden niemals kopiert. Stattdessen wird der zu duplizierende Block als Funktion deklariert und diese an mehreren Stellen aufgerufen.

## Programmierregel 7 Schnittstellen von Funktionen werden mit aussagekräftigen Kommentaren versehen, die erklären, was die Funktion leistet. 
Nur in begründeten Ausnahmefällen kann im Kommentar auf die Implementierung eingegangen werden. Funktionsname und Parameter sind
entsprechend ihres Einflusses auf das Ergebnis aussagekräftig zu benennen.

## Programmierregel 9 Konstruktorfunktion und Datentyp werden (evtl. bis auf die Unterscheidung im Anfangsbuchstaben) identisch benannt
Diese Konvention wird uns auf die gängige Praxis hinleiten, dass Konstruktoren entsprechend des
Datentyps benannt werden, den sie konstruieren. In Java werden beide sogar exakt identisch (Anfangsbuchstaben
jeweils groß) bezeichnet.

## Programmierregel 10 Spezialisierungen in mehreren Argumenten sollten so ausgeführt werden, dass es für alle Typkombinationen in den Aktualparametern stets eine kleinste Implementierung gibt
Eine kleinste Implementierung liegt genau dann vor, wenn es für jedes e in der Menge Implse genau ein
minimales Element gibt (dieses ist dann das kleinste)

## Programmierregel 11 Funktionen sollten nicht tiefer sein, als 3 Ebenen
execute()
{
  // 1 Deep
  if(something == true)
  {
     //2 Deep
     foreach(item : List)
     {
        //3 Deep maximum
        if(somethingElse == false)
        {
           //too Deep. Time to Refachtor!!
        }
     }
  }
}
Lösung: 
* Extraktion (Code in neue Methode auslagern)
* Invertion Reihenfolge von Conditionen ändern, für frühen Return

## Programmierregel 12: Namensgebung sollte ausagekräftig sein
* Eine Variable sollte niemals aus nur einem Buchstaben bestehen
* Variablenname sollte niemals Abkürzungen sein
* Keine Datentypen im Variablnamen (Hungarien Notation)
* Units können in Namen stehen wenn es keine Bessere Lösung gibt mit einem allgemeinen Datentyp wie C# TimeSpan.TotalSeconds
* Klassen sollten nicht "Base" oder "Abstract" im Namen haben. Eine Klasse sollte nicht Helper heißen  
