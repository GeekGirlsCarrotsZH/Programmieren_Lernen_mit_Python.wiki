Skip to content
This repository
Search
Pull requests
Issues
Marketplace
Explore
 @slmueller
Sign out
1
0 1 slmueller/Programmieren_Lernen_mit_Python
 Code  Issues 0  Pull requests 0  Projects 0  Wiki  Insights  Settings
Editing Kursunterlagen Teil 1

Kursunterlagen   Teil 1
 
    Edit mode:  

## 1. Logge Dich ein:
a) Auf www.pythonanywhere.com cklicke auf “Log In”. Gib Deinen Username und Passwort ein.<br>
Dein Screen sieht etwa so aus: <br><br>
![Kurs_Teil1_Bild1](https://github.com/slmueller/Programmieren_Lernen_mit_Python/blob/master/Kurs_Teil1_Bild1.png)
<br><br>

b) Klicke auf “Files”
<br>
![Kurs_Teil1_Bild2](https://github.com/slmueller/Programmieren_Lernen_mit_Python/blob/master/Kurs_Teil1_Bild2.png)
<br><br>

c) Gib “ErsteSchritte.py” als Dateinamen ein und klicke auf “New File”.  <br>
![Kurs_Teil1_Bild3](https://github.com/slmueller/Programmieren_Lernen_mit_Python/blob/master/Kurs_Teil1_Bild3.png)
<br><br>

Das erstellt eine neue Datei. Du kannst nun Befehle in die Datei eingeben und diese speichern (****“Save”****) oder laufen lassen (**“>>> Run”**).
<br>
![Kurs_Teil1_Bild4](https://github.com/slmueller/Programmieren_Lernen_mit_Python/blob/master/Kurs_Teil1_Bild4.png)
<br><br>


d) Öffne eine Konsole indem Du auf “Bash Console here” klickst. 
Das startet eine Konsole mit Python Version 3.6.
<br>
![Kurs_Teil1_Bild5](https://github.com/slmueller/Programmieren_Lernen_mit_Python/blob/master/Kurs_Teil1_Bild5.png)
<br><br>

## 2. Der erste Befehl:
Tippe print(“Hello, world”) in die Konsole hinter dem Prompt (>>>). Drück die Enter-Taste.
```python {.line-numbers}
>>> print("Hello, world")
Hello, world
```

`print` ist ein Befehl/eine Funktion die den Input in Klammern nimmt und in der Konsole anzeigt.
Wir haben sie mit `“Hello, world”` gefüttert, daher wird der Satz in der Konsole angezeigt.

Die Konsole funktioniert immer gleich: 
Man tippt hinter dem Prompt (`>>>`) etwas ein und das Resultat erscheint darunter. Sobald ein neuer Prompt erscheint kann man einen neuen Befehl eingeben.
<br><br>

## 3. Python als Taschenrechner:
Python kann auch rechnen. Tippe die folgenden Berechnungen ein und sieh was passiert.


```python {.line-numbers}
>>> 6 + 2
8
>>> 6 - 2
4
>>> 6 * 2
12
>>> 6 / 2
3.0
>>> 7 / 2
3.5
```

Zahlen werden automatisch in Brüche umgewandelt.
<br><br>


## 4. Befehle in Dateien speichern:

**Tipp: Wenn Du etwas das Du zuvor getippt hast wiederholen möchtest, benutze die aufwärtszeigende Pfeiltaste auf Deiner Tastatur.**

Trotz dieser Abkürzung ist es auf Dauer mühsam nur mit der Konsole zu arbeiten. Jedes Mal wenn Du das Programm schliesst geht alles verloren was Du zuvor eingetippt hast. Es lohnt sich Deinen Code als Python-Datei abzuspeichern. 

Dies können wir im oberen Feld machen:
Tippe `print(“Hello, world”)` in die Datei klicke auf **“Run”**. Wieder wird `“Hello, world”` in der Konsole angezeigt.
<br>
![Kurs_Teil1_Bild6](https://github.com/slmueller/Programmieren_Lernen_mit_Python/blob/master/Kurs_Teil1_Bild6.png)
<br>


Klicke auf **“Save”** um die Datei zu speichern. Sie ist nun im Dashboard sichtbar unter **“Files”**. Damit kannst Du Deine Arbeit jederzeit unterbrechen, das Programm schliessen, und den Code später wieder öffnen. 
<br>
![Kurs_Teil1_Bild7](https://github.com/slmueller/Programmieren_Lernen_mit_Python/blob/master/Kurs_Teil1_Bild7.png)
<br><br>

## 5. Kommentare

Wenn man einzelne Befehle nicht ausführen möchte kann man sie auskommentieren. Ausserdem kann man die Kommentare für Erklärungen benutzen.

```python 
# Dies ist ein Kommentar  
# print(“Hello world”)      #Der Befehl wird nicht mehr ausgeführt  
""" 
Man kann auch mehrere 
Linien auskommentieren. 
"""  
```
<br><br>

## 6. Variablen

Die Resultate von Befehlen kann man in Variablen speichern. Z.B. anstatt jedes Mal 3.1415926 einzutippen können wir den Wert als pi speichern: 

```python
pi = 3.1415926      # Wert ist als pi gespeichert  
2 * pi * 5          # Jedes Mal wenn wir den Wert wieder brauchen rufen wir pi auf  
kreisumfang = 2 * pi * 5    # Wir können das Resultat einer Berechnung ebenfalls als Variable speichern  
	  
# Wir können mehrere Variablen kombinieren  
a = 5  
b = 3  
c = a + b  
	  
#  Wir können auch den Wert von x verändern:  
x = 5  
x = x + 1   # => 6  
```

Für Variablennamen gelten folgende Regeln:
1. Sie müssen mit einem Buchstaben oder _ beginnen
1. Sie enthalten nur Buchstaben, Ziffern oder _

Erlaubt:    dinge3, ich_mag_dich, bAsTa <br>
Verboten:    3dinge, ich-mag-dich, $basta!

Ausserdem gibt es in Python einige Wörter die eine spezielle Bedeutung haben. Auch diese dürfen als Variablennamen nicht verwendet werden.

Beispiele:
```python
and      assert   break    del      if	elif	else	while	import	in	is	not	or
```

_Zusatzwissen:_

_Bei einfachen Datentypen enthält die Variable direkt den gespeicherten Wert (z.B. x = 5). Bei komplexeren Datentypen ist die Variable nur ein Pointer der auf den Ort in der Memory zeigt wo die Variable gespeichert ist (z.B. Listen, Dictionary)._
<br><br>

## 7. Datentypen

Python hat mehrere built-in Datentypen.

| Datentyp | Beispiel |	Kommentar |
|----------|----------|-----------|
| int | schuhgrösse = 38 | 
| long	| erdbevölkerung = 7000000000 |	long kann mehr Ziffern enthalten als int |
| float | pi = 3.14159 | Zahl mit Kommastellen |
| string | “Das ist ein String.” | Text |
| bool | ich_mag_schokolade = true ich_mag_rosenkohl = false | Wahr/falsch |
| None | meineGiraffe = None | Nullwert, leere Variable |

Man kann verschiedene Datentypen ineinander umwandeln:

```python
# int in string umwandeln  
eineZahl = 356              # int  
einString = str(eineZahl)   # string  
print(“Tage im Jahr: “ + einString) # ohne Umwandlung in string gäbe es eine Fehlermeldung
	  
# string in int umwandeln  
einString = “200”               # string  
eineZahl = int(einString)       # int  
eineZahl = int(“irgendetwas)    # error  
```

Wir haben bereits einige Operationen mit Zahlen gesehen, z.B. Addition. Hier folgen ein paar Beispiele was man mit strings alles machen kann.

```python
# Strings:  
# Probiere das direkt in der Konsole aus  
name = “Elsa”  
len(name)   # Länge = 4 Buchstaben  
name[0] # index, 1. Position = 0, => E  
name[1] # => l  
name[1:2]   # Abschnitt Position 1 – 2 => ls  
	  
# Zusammensetzen:  
info = “ die Königin aus Frozen”  
zusammengesetzt = name + info   # => Elsa die Königin aus Frozen  
print(zusammengesetzt)  
	  
print(name * 3) # Multiplikation vervielfacht den string => ElsaElsaElsa  
```
<br><br>

## 8. Input/Output von der Konsole

Manchmal möchte man den User nach einem Wert fragen. Das macht man mit dem Wort input. Durch input kriegt man den Wert den der User in die Konsole eingibt.

```python
userZahl = input('Tippe eine Zahl ein: ')     
# Der Prompt ist jetzt >>>Tippe eine Zahl ein: .  
# Sobald der User etwas eintippt wird das als string in userZahl gespeichert  
	  
# Wir möchten dem User die Zahl hoch zwei zurückgeben:  
eineZahl = int(userZahl)    # konvertiere den string in eine Zahl  
eineZahl = eineZahl**2  # hoch zwei  
print('Deine Zahl hoch zwei ist: ' +  str(eineZahl))    # konvertiere zurück in einen string und zeige das Resultat an  
```
<br><br>


## 9. Listen

Ein weiterer Datentyp sind Listen. Wie der Name schon sagt handelt es sich dabei um eine Liste von Elementen. Unten siehst Du verschiedene Operationen die man mit Listen machen kann.

```python
# Liste  
zahlen = [4, 5, 6]                                                 # Liste mit 3 Zahlen  
namen = [“Andrea”, “Laura”, “Stefan”, “Andrea”]  # Elemente können mehrmals vorkommen  
# kann unterschiedliche Datentypen enthalten:  
erinnern = ["Abo bezahlen Juni", 12345, "Passwort1", [101, 853, 250]];  
print(erinnern)  
	  
# Beispiel: Früchtekorb  
li = [] # leere Liste  
	  
# append – ans Ende der Liste anhängen  
li.append(“Apfel”)  
li.append(“Trauben”)  
li.append(“Birne”)  
li.append(“Banane”)  
li.append(“Kiwi”)  
print(li)  
	  
# Ein Element auswählen: Index beginnt bei 0  
# [Apfel, Trauben, Birne]  
# Probier das direkt in der Konsole aus  
li[0]                   # => Apfel, print(li[0])  
li[1]                   # => Trauben  
li[-1]                  # letztes Element => Birne  
li[1:2]                 # Abschnitt => [Trauben, Birne]  
	  
# Element an einer bestimmten Stelle einfügen  
li.insert(0, “Ananas”)  # => [Ananas, Apfel, Trauben, Birne]  
print(li)  
	  
# Sachen aus dem Korb nehmen:  
# pop – Element vom Ende wegnehmen  
li.pop()                # Kiwi essen => [Ananas, Apfel, Trauben, Birne, Banane]  
print(li)  
banana = li.pop()       # Banane für später aufheben => [Ananas, Apfel, Trauben, Birne]  
del li[0]               # Element an Position 0 wegnehmen => [Apfel, Trauben, Birne]  
li.remove(“Trauben”)    # das Element löschen wenn es das erste Mal vorkommt  
print(li)  
	  
li.sort()               # liste alphanumerisch sortieren
# funktioniert nur wenn alle Elemente den gleichen Datentyp haben  
	  
li2 = li[:]             # neue Kopie der Liste machen  
# li2 = li, würde dazu führen, dass beide Variablen zur selben Liste zeigen. D.h. wenn li verändert wird, so ändert auch li2  
```
<br><br>


## 10. Dictionary

Ein weiterer Datentyp ist der Dictionary. Jeder Eintrag in einem Dictionary besteht aus einem Key und einem Value. Du kannst Dir das wie bei einem richtigen Wörterbuch vorstellen: Der Key ist das Wort das man nachschlägt (z.B. Apfel) und der Value ist der dazugehörige Eintrag (“rundliche Frucht”). 

Unten siehst Du verschiedene Operationen die man mit dem Dictionary machen kann.

```python
# Dictionary: wie ein Wörterbuch, 1 Wort (Key) – 1 Definition (Value)  
telefonbuch = {}  
telefonbuch = {"Andrea": "079 876 54 32", "Laura": "044 765 34 23"} # Keys müssen einzigartig sein  
telefonbuch["Heinz"] = "079 892 23 09"                           # Element hinzufügen  
print(telefonbuch)  
telefonbuch["Heinz"] = ["Meier", "Bahnhofstrasse 9", "Dübendorf"]   # Werte können unterschiedliche Datentypen sein, z.B. eine Liste  
del telefonbuch["Heinz"]                                            # Eintrag löschen  

# Einträge abrufen  
# ein Dictionare ist ungeordnet! telefonbuch[1] funktioniert nicht.  
telNr = telefonbuch["Laura"]            # Einträge werden über ihre Keys abgerufen  
telefonbuch[“Andrea] = "0448566666"     # Wert ändern  
telefonbuch[“Elefant”]                  # Error  
"Elefant" in telefonbuch                # Schauen ob Elefant im Telefonbuch => False  
telefonbuch.get("Andrea")        
telefonbuch.get(“Elefant”)              # None --> kein Error!  
	  
# Alle Keys / Values auf einmal  
print(telefonbuch.keys())               # alle Namen  
print(telefonbuch.values())             # alle Nummern  
# Einträge in keys und values haben nicht zwingend dieselbe Reihenfolge  
```
