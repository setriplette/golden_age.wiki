
## Document analysis for the standard Lope play. **These are TEI tags.**
Our texts come from different sources, but the basic parts for Lope plays include:
* front matter, which includes only the title and a cast list. We're not looking at performance history in this project.
* the body of the text, which should contain divs for acts and scenes

## What nests inside front?
`<front><title>La dama boba</title><castList></castList>`
*inside castList, we have castItem, with role and roleDesc nested within
`<castItem><role>Nise</role><roleDesc>dama</roleDesc></castItem>`
* This is where unique xml:ids get assigned for drama in TEI. Your xml:id is the character's name (or part of it, if it is long) and a word that identifies the play. Role doesn't allow much inside it.
`<role xml:id="Nise_boba">`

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