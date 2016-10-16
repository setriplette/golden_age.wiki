Our cast lists for plays will be coded as front matter with nested elements `<castList>`, `<listItem>` and `<role>`, with xml:ids assigned on the roles. There may be other words in the cast list that would correspond to the TEI element `<roleDesc>`. If you have those, code them as well (I thought of a reason it would be good to have this). Below I have the cast list for "La dama boba":

`<front><castList><castItem>LISEO, <roleDesc>caballero</roleDesc>.</castItem>`

`<castItem><role xml:id="Turín_boba">TURÍN</role>, <roleDesc>lacayo</roleDesc.</castItem>`

`<castItem><role xml:id="Leandro_boba">LEANDRO</role>, <roleDesc>caballero</roleDesc>.</castItem>`

`<castItem><role xml:id="Otavio_boba">OTAVIO</role>, <roleDesc>viejo<roleDesc>.</castItem>`

`<castItem><role xml:id="Miseno_boba">MISENO</role>, <roleDesc>su amigo<roleDesc>.</castItem>`
`</castList></front>`

The important thing to note here is that when I've assigned an xml:id for the role names, I've appended to the character name a one-word signifier for their play. We are going to have lots of Pedros and Celias, and we will want to tell them apart.

For the plays we're working on now, use "cantaro" and "pilgrim" as your identifiers. If we do other works, pick a word or word part that is memorable. For example, for Peribáñez, I might use peri, because it's unique, and for Gatomaquia, I might use gato.

So Doña María of "La moza de cántaro" will have `xml:id = "María_cántaro"`

My favorite character ever, Mizifuf of La gatomaquia, would have `xml:id="Mizifuf_gato"`

In the prose works we do, we will assign an xml:id the first time the character is named and also tag them with `persName type="fict"`

