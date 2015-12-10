
# Scenario Description
## Vorbemerkungen:
 
Das Verfassen, Redigieren oder Erweitern von Wikipedia-Artikeln erfolgt im Browser unter Verwendung der Wikipedia-eigenen Formatierung /Notation (Wiki-Markup).
* https://en.wikipedia.org/wiki/Wiki_markup
* https://de.wikipedia.org/wiki/Wikitext
 
Wenngleich es „WYSIWYG-Editoren“ gibt (Open Office), arbeiten offenbar die meisten Editoren meist direkt auf Ebene Auszeichnungsprache (Wiki-Markaup).
 
## Funktionale Anforderung:
 
Das Tool unterstützt die Wikipedia-Editoren dabei, einen zu erfassenden Artikel mit passenden „Medienobjekten“ (e.g. Fotos) aus dem Fundus von Wikicommons, sowie passenden Literaturverweisen zu ergänzen bzw. zu unterlegen.
 
Das Tool funktioniert analog der derzeitigen „ChromeBrowser Extension“, wohl einfach „abgespeckt“ und kann vom Nutzer aktiviert oder deaktiviert werden. Das Tool generiert Queries kontextabhängig (passiv) aufgrund des jeweiligen, gerade geschriebenen Textes (s. dazu ev. Funktion in „EEXCESS Moodle Extension“); es können aber auch manuell (aktiv) Suchen gestartet werden. Das Tool zeigt also „aussenstehende“ Inhalte in einem eigenen, ein- und ausblendbaren Fenster. Das Tool erkennt, ob der Nutzer sich auf einer Wikipedia Seite befindet und auch in welcher sprachlichen Instanz (DE.wikipedia.org, EN.wikipedia.org).
 
Das Tool durchsucht bzw. befragt in einer ersten Version „nur“ 2 unterschiedliche Ressourcenbereiche:

1.       Wikicommons                                  Medien-DB von Wikimedia, also gewissermassen Wikimedia-Intern
2.       Literaturverzeichnisse                  wie z.b. Mendeley, ZBW, also Wikimedia-Extern
 
Treffer / Kandidaten entweder aus Wikicommons bzw. den angefragten bibliographischen Quellenbeständen werden angezeigt (z.b. per Auswahlbutton bzw. Reiter „Bilder Wikicommons“ bzw. „Literaturreferenzen“) und sind per click in den zu editierenden Text übernehmbar bzw. dort einzubauen unter Einhaltung der korrekten Notation in Wikipedia (Wikimarkup).
 
Es existieren auf Wikipedia selbst mehrere Artikel, die sich eben mit dem „Verfassen von Artikeln“ beschäftigen, als Anleitungen. So z.b. zum Zitieren bzw. Einfügen von Literaturverweisen:
https://de.wikipedia.org/wiki/Wikipedia:Literatur#Literaturverweise_im_Text

### Optional
* Bilder anzeigen, die „in ähnlichen, themenverwandten Wikipedia-Artikeln“ bereits angezeigt sind.
* Anzeigen von weiteren Bildern etc., die NICHT auf Wikicommons zu finden sind (hier muss das Lizenzproblem vorher gelöst sein)