
## Document analysis for the standard Lope play. **These are TEI tags.**
Our texts come from different sources, but the basic parts for Lope plays include:
* front matter, which includes only the title and a cast list. We're not looking at performance history in this project.
* the body of the text, which should contain divs for acts and scenes

## What nests inside front?

* The front matter for Lope plays are simple. They contain the title (maybe), a cast list, and sometimes a stage direction.

`<front><title>La dama boba</title><castList></castList>`

*inside castList, we have castItem, with role and roleDesc nested within

`<castItem><role>Nise</role><roleDesc>dama</roleDesc></castItem>`

* If we have a stage direction in the front matter, code it in the element `<set></set>` and let it be a sibling of title and castList.

* Unique xml:ids can be assigned for each character so we can identify them across the project. Your xml:id is the character's name (or part of it, if it is long) and a word that identifies the play. For now, we're going to assign them as an attribute on role name, as role doesn't allow much else as an attribute.
`<role xml:id="Nise_boba">`

## What nests inside body?



* Inside body, our large containers are acts (always three in Lope) and scenes (many).
* The word for act in Spanish is "acto" or "jornada"
* The word for scene is "escena", and the editing convention appears to be to declare a new scene any time a character enters or exits.
* Acts and scenes are tagged as attributes on `<div>` with attribute `n=` to tell their number

`<div type="act" n="1">`

`<div type="scene" n="1">`

* the basic body structure is as follows:
`<body><div type="act" n="1"><div type="scene" n="1"></div></div></body>`

## What nests inside each scene?


* The scenes usually begin with a simple stage direction that tells us who is on stage. For example:
`<stage>FINEA. CELIA. Dichos.</stage>`

* If you see "dichos," all that means is that the characters who didn't specifically exit in a stage direction at the end of the previous scene are still there.

* After the stage directions, we get our speeches, which we code in the element sp. This element surrounds the speaker name and the lines he/she says

`<sp><speaker who="#Finea_boba">FINEA</speaker><l>A line of text goes here</l></sp>`

* Most speakers speak more than one verse line. It is possible for the meter of a single line to continue across speakers, but we are going to ignore that and pretend they are separate lines as some editions do for simplicity.

* Speakers should have an attribute: `<speaker who="#Casilda">` with their reference code as named in their xml:id inside the quotation marks. Each dramatic speaker will be assigned a unique xml:id, which the first person to tag the play will determine, and which will be stored in our site index. 
* Never assign an xml:id twice. It exists just once inside your entire set of related xml documents.

## What pseudomarkup do I remove?

* Remove the words for act and scene, like "Jornada I" or "Acto I" and "Escena XXVII." We are putting this information in attributes on div.

* Remove colons after speaker names but leave in the actual name

* Remove all notes and editor commentary 