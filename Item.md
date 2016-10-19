#Item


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


##Tabellendarstellung

###Attribute
- Title		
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


###Aktionen
- View Item 
- Edit Item
- Trash Item 
- Show All Reviews
- Add New Review
- View Learning Outcome
- Edit Learning Outcome


###Bulk Aktionen
- View Items
- Trash Items
- Add Items To Basket 


##Rechte

Auf Basis eines Item Status sowie der Nutzerrolle gelten folgende Rechte:

User 			| Can View						| Can Edit						| Set Status To
-----			| -----							| -----							| ------
Item Creator 	| yes							| yes (if status not published)	| Draft or Pending
Role "Author"	| yes (if status not Draft)		| no							| -
Role "Editor"	| yes 							| yes 							| Draft, Pending or Published
