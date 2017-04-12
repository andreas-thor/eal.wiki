# Item


Ein Item hat einen Titel, einer Fall-/Problemvignette sowie eine Aufgabenstellung.
Je nach Type des Items (Single Choice, Multiple Choice) gibt es mehrere Antwortoptionen mit zugehörigen Punktzahlen.
Ein Item kann einem Learning Outcome zugeordnet sein.
Analog zum Learning Outcome sind einem Item ein Anforderungsstufe sowie ein oder mehrere Terme aus der Domänen-Taxonomie zugeordnet sein.
Die Item-Zuordnungen können dabei jeweils von den Learning-Outcome-Zuordnungen abweichen.  


Nachfolgende Abbildung zeigt ein Beispiel eines Items, welches sich auf das [beispielhafte Learning Outcome](LO) bezieht.

[[https://github.com/andreas-thor/eal/blob/master/doc/Example_Item.png|alt=Example for Item]]

Jedes Item hat einen von drei möglichen Stati (der sich im Verlauf des Prozesses der Item-Erstellung ändert): 
- Draft: Während des Entwurfs eines Items; noch nicht für den Begutachtungsprozess vorgesehen
- Pending: Item ist in der Begutachtungsphase
- Published: Item ist durch Editor publiziert worden


## Tabellendarstellung

Mittels "Screen Options" lassen sich die angezeigten Attribute sowie die Anzahl der Items pro Seite auswählen.

### Attribute
- Title	
- Id: Eindeutige Id	
- Date: Datum der letzten Änderung)				
- Type: Single Choice oder Multiple Choice)
- Taxonomy: Termannotationen aus Domänentaxonomie  			
- Author
- Points: Maximalpunktzahl			
- FW: Level Faktenwissen (Erinnern, Verstehen, Anwenden, Analysieren, Evaluieren, Erschaffen) 			
- KW: Level Konzeptwissen
- PW: Level Prozesswissen
- Reviews: Anzahl der Reviews
- Learn. Out.: zugeordnetes Learning Outcome
- Difficulty: Schwierigkeitsgrad (auf Basis importierter Testergebnisse; zwischen 0 und 1 in 0.1-Schritten)
- Note: Notiz
- Flag



### Aktionen
- View Item 
- Edit Item
- Trash Item 
- List All Reviews: Tabellendarstellung aller Reviews zum Item
- View All Reviews: Ansicht aller Reviews inkl. Item
- Add New Review
- View Learning Outcome
- Edit Learning Outcome


### Bulk Aktionen
- View Items
- View Items incl. Reviews
- Trash Items
- Add Items To Basket 
- Mark Items: Flag wird gesetzt
- Unmark Items: Flag wird entfernt
- Publish Items: Status wird auf Publised gesetzt
- Set Items To Pending Review: Status wird auf Pending gesetzt
- Revert To Draft: Status wird auf Draft gesetzt

## Rechte

Auf Basis eines Item Status sowie der Nutzerrolle gelten folgende Rechte:

User 			| Can View						| Can Edit						| Set Status To
-----			| -----							| -----							| ------
Item-Autor 		| yes							| yes (if status not published)	| Draft or Pending
Role "Author"	| yes (if status not Draft)		| no							| -
Role "Editor"	| yes 							| yes 							| Draft, Pending or Published
