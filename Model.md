Datenmodell
===========

Die folgende Abbildung zeigt das Datenbankschema der Contao-Erweiterung *Books*.

[[/Images/Model.png|alt=Datenbankschema für Bücher]]

Die Tabelle `tl_book` enthält die Bücher und die Tabelle `tl_chapter` deren
Kapitel. Der Inhalt der Kapitel setzt sich aus Inhaltselementen zusammen, die in
der Tabelle `tl_content` gespeichert werden. Die Tabellenzeilen bilden eine
Baumstruktur über `pid`.

Die Tabelle `tl_content` wird um die Spalte `book` erweitert, um ein neues
Inhaltselement *Buch* einzuführen. Mit diesem Inhaltselement kann der Nutzer ein
Buch im Frontend lesen.
