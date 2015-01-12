- "Variablen" werden mit `!require` angegeben, damit das Constrain nicht gebrochen wird
- So selten wie möglich eine Constrain Strength angeben, die Reihenfolge der Regeln reicht oft schon aus
- Min- und Max-Angaben werden aber mit `!require` angegeben, da es harte Grenzen sind
- Wann verwendet man Position (`left` / `right` / `top` / `height`), wann besser Dimension (`height` / `width`) 
    + Bei Zentrierung von Objekten besser `width` in Kombination mit `center-x` bzw. height mit `center-y`
    + Sonst `left` / `right` / `top` / `height`
Angaben left/right und width bzw. top/bottom und height wenn möglich nicht mischen
- width und height sind den Positionsangaben vorzuziehen (da weniger Angaben)
- Margin komplett vermeiden, da Margins Auswirkungen auf die Position haben