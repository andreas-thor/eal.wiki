 
E-Assessment Literacy
===

[jghjdf](eal/tree/master/EAssLit_wide.png)

<a href="../blob/master/README.md">fkdfjkldkfj1</a>
<a href="../blob/master/EAssLit_wide.png">fkdfjkldkfj2</a>

<a href="blob/master/EAssLiT.pdf">fkdfjkldkfj3</a>




[Präsentation](https://github.com/andreas-thor/eal/blob/master/EAssLit_wide.png)
[Präsentation](https://github.com/andreas-thor/eal.wiki/blob/master/EAssLiT.pdf)

[Item](Item)


Rollen- und DomÃ¤nenkonzept
----

** DomÃ¤ne**

Eine DomÃ¤ne reprÃ¤sentiert eine Arbeitsgruppe. Sie besteht aus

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





