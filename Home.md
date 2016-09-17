 
E-Assessment Literacy
===



Rollen- und Domänenkonzept
----

** Domäne**

Eine Domäne repräsentiert eine Arbeitsgruppe. Sie besteht aus

* einer Taxonomy
* zugeordneten Nutzern

Nutzer können unterschiedlichen Domänen zugeordnet sein (und dort auch unterschiedliche Rollen einnehmen).
Während der Arbeit wird immer eine *aktuelle Domäne* verwendet.
Die dabei erstellten Items und Learning Outcomes "gehören" dann zur Domäne.
Nutzer arbeiten grundsätzlich nur mit Items / Reviews / Learning Outcomes der aktuellen Domäne.
Die aktuelle Domäne kann der Nutzer jederzeit umstellen (aus der Liste der ihm zugeordneten Domänen).



**Rollen**

Es gibt für jede Domäne zwei Rollen: 
- Author: "normaler" Nutzer, der Items erstellen, eigene Items überarbeiten und andere Items begutachten kann
- Editor: "privilegierter" Nutzer, der alle Items bearbeiten und "publizieren" kann





**Items**

Items haben einen Status
- Draft: Während des Entwurfs eines Items; Item ist sichtbar für den Item Creator
- Pending: Item ist in der Begutachtungsphase; sichtbar für alle
- Published: Item ist durch Editor publiziert worden; sichtbar für alle


User 			| Can View						| Can Edit						| Set Status To
-----			| -----							| -----							| ------
Item Creator 	| yes							| yes							| Draft or Pending
Role "Author"	| yes (if status not Draft)		| no							| -
Role "Editor"	| yes 							| yes (if status not Draft)		| Pending or Publish


**Reviews**

Reviews haben einen Status
- Draft: Während des Entwurfs des Reviews; nur sichtbar für den 
- Published: Review ist fertig gestellt

User 			| Can View						| Can Edit						
-----			| -----							| -----							
Review Creator 	| yes							| yes							
Role "Author"	| yes (if status not Draft)		| no							
Role "Editor"	| yes 							| yes (if status not Draft)		



** Learning Outcomes**

Learning Outcomes (LO) haben keinen Status bzw. immer den gleichen (published).


User 			| Can View						| Can Edit						
-----			| -----							| -----							
LO Creator 		| yes							| yes							
Role "Author"	| yes 							| yes							
Role "Editor"	| yes 							| yes 



Tabellen
----

Item				Review				LearnOut
* item_title		* review_title		* learnout_title
* date				* date
* item_type			* item_type
* item_author		* item_author
					* review_author
* level_FW								* level_FW
* level_PW								* level_PW
* level_KW								* level_KW
* item_points
					* score
					* level
					* overall
* no_of_reviews
* learnout
* difficulty
										* items



