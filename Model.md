Datenmodell
===========

Die folgende Abbildung zeigt das Datenbankschema der Contao-Erweiterung *Books*.

![Datenbankschema für Bücher](https://github.com/falkoschumann/contao-books/wiki/blob/master/Images/Model.png)

Die Tabelle `tl_book` enthält die Liste der Bücher. Die Kapitel der Bücher sind in der Tabelle `tl_book_chapter`enthalten. Der Inhalt der Bücher setzt sich aus Inhaltselementen zusammen, die in der Tabelle `tl_content` gespeichert werden.

Die Tabelle `tl_content` wird um die Spalte `book` erweitert, um ein neues Inhaltselement *Buch* einzuführen. Mit diesem Inhaltselement kann der Nutzer ein Buch lesen.
