 
E-Assessment Literacy
===



Dokumente
---

* <a href="../blob/master/doc/EAssLiT.pdf">Pr�sentation auf dem Workshop on e-Learning 2016</a>


Content Typen
---
* [Item](Item)
* [Review](Review)
* [Learning Outcome](LO)
 

Rollen- und DomÃ¤nenkonzept
----

** Dom�ne**

Eine Dom�ne reprÃ¤sentiert eine Arbeitsgruppe. Sie besteht aus

* einer Taxonomy
* zugeordneten Nutzern

Nutzer kÃ¶nnen unterschiedlichen DomÃ¤nen zugeordnet sein (und dort auch unterschiedliche Rollen einnehmen).
WÃ¤hrend der Arbeit wird immer eine *aktuelle DomÃ¤ne* verwendet.
Die dabei erstellten Items und Learning Outcomes "gehÃ¶ren" dann zur DomÃ¤ne.
Nutzer arbeiten grundsÃ¤tzlich nur mit Items / Reviews / Learning Outcomes der aktuellen DomÃ¤ne.
Die aktuelle DomÃ¤ne kann der Nutzer jederzeit umstellen (aus der Liste der ihm zugeordneten DomÃ¤nen).



**Rollen**

Es gibt fÃ¼r jede DomÃ¤ne zwei Rollen: 
- Author: "normaler" Nutzer, der Items erstellen, eigene Items Ã¼berarbeiten und andere Items begutachten kann
- Editor: "privilegierter" Nutzer, der alle Items bearbeiten und "publizieren" kann





**Items**



**Reviews**

Reviews haben einen Status
- Draft: WÃ¤hrend des Entwurfs des Reviews; nur sichtbar fÃ¼r den 
- Published: Review ist fertig gestellt

User 			| Can View						| Can Edit						
-----			| -----							| -----							
Review Creator 	| yes							| yes							
Role "Author"	| yes (if status not Draft)		| no							
Role "Editor"	| yes 							| yes (if status not Draft)		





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





