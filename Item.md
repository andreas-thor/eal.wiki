#Item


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
- PW: Level Prozesswissem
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

**Status**

Items haben einen Status
- Draft: Während des Entwurfs eines Items; Item ist sichtbar für den Item Creator
- Pending: Item ist in der Begutachtungsphase; sichtbar für alle
- Published: Item ist durch Editor publiziert worden; sichtbar für alle


**Rechte**

Auf Basis eines Item Status sowie de Nutzerrolle gelten folgende Rechte:

User 			| Can View						| Can Edit						| Set Status To
-----			| -----							| -----							| ------
Item Creator 	| yes							| yes (if status not published)	| Draft or Pending
Role "Author"	| yes (if status not Draft)		| no							| -
Role "Editor"	| yes 							| yes 							| Draft, Pending or Published
