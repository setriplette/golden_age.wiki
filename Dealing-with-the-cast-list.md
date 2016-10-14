Our cast lists for plays will be coded as front matter with nested elements `<castList>`, `<listItem>` and `<role>`, with xml:ids assigned on the roles. There may be other words in the cast list that would correspond to the TEI element `<roleDesc>`, but for the moment I'm not seeing a reason to code those. Below I have the cast list for "La dama boba":

`<front><castList><castItem>LISEO, caballero.</castItem>
<castItem><role xml:id="Turín_boba">TURÍN</role>, lacayo.</castItem>
<castItem><role xml:id="Leandro_boba">LEANDRO</role>, caballero.</castItem>
<castItem><role xml:id="Otavio_boba">OTAVIO</role>, viejo.</castItem>`

<castItem><role xml:id="Miseno_boba">MISENO</role>, su amigo.</castItem>
<castItem><role xml:id="Laurencio_boba">LAURENCIO</role>, caballero.</castItem>
<castItem><role xml:id="Duardo_boba">DUARDO</role>, caballero.</castItem>
<castItem><role xml:id= "Feniso_boba">FENISO</role>, caballero.</castItem>

<castItem><role xml:id="Rufino_boba">RUFINO</role>, maestro.</castItem>
<castItem><role xml:id="Nise_boba">NISE</role>, dama.</castItem>
<castItem><role xml:id="Finea_boba">FINEA</role>, su hermana.</castItem>
<castItem><role xml:id="Clara_boba">CLARA</role>, criada.
</castItem>
<castItem><role xml:id="Celia_boba">CELIA</role>, criada.</castItem>
<castItem><role xml:id="Pedro_boba">PEDRO</role>, lacayo.</castItem>
<castItem><role xml:id= "Músicos_boba">MÚSICOS</role></castItem>
<castItem><role xml:id= "Maestro_boba">UN MAESTRO</role> de danzar</castItem></castList></front>`

The important thing to note here is that when I've assigned an xml:id for the role names, I've appended to the character name a one-word signifier for their play. We are going to have lots of Pedros and Celias, and we will want to tell them apart.

For the plays we're working on now, use "cantaro" and "pilgrim" as your identifiers. If we do other works, pick a word or word part that is memorable. For example, for Peribáñez, I might use peri, because it's unique, and for Gatomaquia, I might use gato.

So Doña María of "La moza de cántaro" will have `xml:id = "María_cántaro"`

