Datenmodell
===========

Die folgende Abbildung zeigt das Datenbankschema der Contao-Erweiterung *Books*.

[[/Images/Model.png|alt=Datenbankschema für Bücher]]

Die Tabelle `tl_book` enthält die Liste der Bücher. Die Kapitel der Bücher sind in der Tabelle `tl_book_chapter` enthalten. Der Inhalt der Bücher setzt sich aus Inhaltselementen zusammen, die in der Tabelle `tl_content` gespeichert werden.

Die Kapitel werden wie folgt typisiert:

  - Der Typ `root` ist ein Wurzelelement und enthält als Kinder alle Kapitel der ersten Ebene eines Buches. Das Wurzelement hat als Inhalt das Abstract des Buches.
  - Der Typ `regular` kennzeichnet ein reguläres Kapitel.

Die Tabelle `tl_content` wird um die Spalte `book` erweitert, um ein neues Inhaltselement *Buch* einzuführen. Mit diesem Inhaltselement kann der Nutzer ein Buch im Frontend lesen.
