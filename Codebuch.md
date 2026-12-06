# Codebuch #

## EDGE- Attribute 
Grundregel: Die Edgelist darf pro Spalte immer nur einen Wert enthalten. Bis auf die ID idealerweise numerisch codiert (als Zahl).

**"from":**
definiert den Sender in gerichteten Netzwerken. Entspricht ID in der Nodelist. Keine Sonderzeichen, nur ein Wort	

**"to":**
definiert den Empfänger in ungerichteten Netzwerken. Entspricht ID in der Nodelist. Keine Sonderzeichen, etc. 	

**"relationship":**
definiert die Art der Beziehung bei multiplexen Netzwerken mit verschiedenen Beziehungsarten	
1 = *Marathon* Läufer zu Marathon
2 = *WM* Läufer zu WM
3 = *Olympia* Läufer zu Olympia

**"time":**
enthält die gelaufene Zeit in Sekunden

**"ranking":**
enthält Platzierung der Läufer:innen bei dem jeweiligen Wettkampf

**"time":**
enthält die Laufzeit der Läufer in Sekunden

**"weight":**
*3* = ranking 1-3,
*2* = ranking 4-10,
*1* = ranking > 10

**"price_money":**
gibt an, wie viel Preisgeld der jeweiligen Platzierung bei den Major Marathons zusteht

## NODE- Attribute
Grundregel: die IDs der Nodelist müssen mit den IDs der Edgelist komplett übereinstimmen. Ausprägungen der Attribute in der Regel numerisch definieren.	

**"id":**
eindeutige Identifikation jedes einzelnen Knotens (vertex), der erfasst wird. Die id setzt sich aus den zwei ersten Buchstaben des Nachnamens und den drei ersten Buchstaben des Vornamens zusammen. Bei Laufevents wird das jeweilige Event (kleingeschrieben) in Verbindung mit der Jahreszahl verwendet.

**"name":**
enthält den Name des Läufers bzw Laufevents 

**"sex":**
dichotome Ausprägung: m - male, w - female

**"age_group":**
*AK1* = 20-29 Jahre, 
*AK2* = 30-34 Jahre,
*AK3* = 35-39 Jahre,
*AK4* = 40-44	Jahre

**"type":**
*1* = Läufer,
*2* = Marathon,
*3* = WM,
*4* = Olympia	

**"country":**
gibt an für welches Land die Läufer:innen laufen

**"club":**
gibt an, ob die Läufer:innen einem der sechst ausgewählten Clubs (NN Running, adidas, ASICS, Brooks Running, Trainingsgruppe Gemedu Dedefo oder 2 Running Club) angehören und wenn ja, welchem

**"age":**
gibt das Geburtsjahr der Läufer an
