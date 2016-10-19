Item
===

**Tabellendarstellung**

Attribute
- item_title		
- date				
- item_type			
- item_author		
- level_FW			
- level_PW			
- level_KW			
- item_points
- no_of_reviews
- learnout
- difficulty


Aktionen
- View Item 
- Edit Item
- Trash Item 
- Show All Reviews
- Add New Review
- View Learning Outcome
- Edit Learning Outcome


Bulk Aktionen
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
