- "Variablen" werden mit `!require` angegeben, damit das Constrain nicht gebrochen wird
- So selten wie möglich eine Constrain Strength angeben, die Reihenfolge der Regeln reicht oft schon aus
- Min- und Max-Angaben werden aber mit `!require` angegeben, da es harte Grenzen sind
- Wann verwendet man Position (`left` / `right` / `top` / `height`), wann besser Dimension (`height` / `width`) 
    + Bei Zentrierung von Objekten besser `width` in Kombination mit `center-x` bzw. height mit `center-y`
    + Sonst `left` / `right` / `top` / `height`
- Sobald mit Constraints positioniert wird, soll man Margin komplett vermeiden, da Margins Auswirkungen auf die Position haben
- Don't mix float- and constraint-based layout in one element level: if you use one constraint to control the position or size of an element, you have to define position and size constraints for all its siblings. Best practice: constraints for containers, normal "flow" layout for elements inside containers. Cf. the different form-examples (`form.html`, `form-constraints.html`, `form-vfl.html`, `form-mixed.html`).