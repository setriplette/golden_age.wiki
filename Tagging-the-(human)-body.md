## Bodies and body parts, of humans or animals but not of texts.

We're going to use a similar tag set as for emotion, again because our plays in verse with element `<l>` are not very flexible.

For a simple body part, in a phrase like "give me your hand" "dadme acá vuestra mano," we tag

`give me your <rs type="body">hand</rs>`

`dadme acá vuestra <rs type="body>mano</rs>`

We are not going to tag parts of speech on the parts of the body, as it is almost always going to be a noun.

## What we don't tag

* For now, don't tag words that are not for body parts but whose etymology contains a part of the body. For example: "handbag," "bulkhead," "palmeta" (slap) or "palmatoria" (cane).
* Don't tag forms of mind, reason, or intelligence (mente, razón, entendimiento, discreción, inteligencia, ingenio) as either body or emotion.
* A "sinrazón" is an injustice. Don't tag this with either body or emotion.
* Don't tag soul. I debated this one, but if we ever tag it, I want it separate from body, as the Golden Age medical texts were tenuous on the mind-body connection. It seems like a religious judgment if I say we tag soul with mind or soul with body, so I think we'd tag all three separately.


## What we do tag that you're not expecting
* Tag "espíritu" or "spirit" when it means the vital spirits that drive the beating of the heart and the circulating of the blood. This is a medical term in the 16th-17th centuries. Don't tag "espíritu" or "spirit" when the same word means "ghost," "soul," or "wit"
* Tag "sangre" or "blood," even if it's being used in a metaphor for ethnicity. If it is, we need a subtype
`su ilustre <rs type="body" subtype="metaphor">sangre</rs>`
`his illustrious <rs type="body" subtype="metaphor">blood</rs>
* some other common body metaphors include mano/hand for handwriting, mano/hand as a declaration of consent to marry, cabeza/head for mind
* If the metaphor is ABOUT a body part, we tag the whole phrase
For example, in Don Quixote, Altisidora refers to DQ's eyes as "dos soles" [two suns]. We tag as
`<rs type="body" subtype="metaphor">dos soles</rs>`
<rs type="body" subtype="metaphor">two suns</rs>`
## Animals
Lope loves cats. We tag the body parts of animals as if they were human, even if the word denotes animal, like hoof or snout.

`Lope booped Mizifuf on his wee kitty <rs type="body">snout</rs>`