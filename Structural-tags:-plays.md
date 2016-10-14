We are using tags from the TEI P5 for both plays and prose.

Our primary tags for the structure of plays are

`<sp>/<sp>`

Around entire speech groups, with `<speaker>` and `<l>` nested inside.

Speakers should have an attribute: `<speaker who="#Casilda">` with their xml:id inside the quotation marks. Each dramatic speaker will be assigned a unique xml:id, which the first person to tag the play will determine, and which will be stored in our site index.

Acts and scenes are tagged as attributes on `<div>` with attribute `n=` to tell their number

`<div type="act" n="1">`
`<div type="scene" n="1">

We are removing pseudomarkup around these, so once you have tagged your divs, you may remove words like "Jornada I" or "Acto I" and "Escena XXVII"

Roman numerals should be rewritten to Arabic.