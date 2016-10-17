## Emotion tagging in poetry and prose
Our issue with emotion tagging is that the TEI `<p>` element in prose is much more permissive than verse `<l>`. We're going to use the very versatile `<rs>` element with some attributes to get at our goals with emotion
* Tag with `<rs type="emotion>` nouns, verbs, adjectives, and phrases for feelings
* Add attribute @ana to tell the part of speech, for example
`<rs type="emotion" ana="noun">amor</rs>`
* When you have an expression of emotion that depends on metaphor, especially when it uses words that would not normally indicate emotions, add a @subtype=metaphor
`<rs type="emotion" ana="phrase" subtype="metaphor">estoy muerto</rs>`

## But what emotion is it?
One of the interesting things about our project is that it's hard to tell. Below are some of the ways I've thought through emotion
* current psychological research defines the four big emotions as happiness, sadness, fear, and anger. If you saw Inside Out, you saw a version of this research dramatized for children!
* psychological models also admit subtypes of the big four, like love, jealousy, rage, melancholy, depression, gratitude, grief, surprise.
* there is always going to be subjectivity in determining what an emotion is. One of our goals is to see if we can describe how Lope represented emotion
* for our project, **do not worry about determining which emotion it is**. Your only goal is to tag when there is emotion. We'll refine this if need be when we see what our output is.

## Tips for identifying emotion in the Golden Age Spanish context
* tag forms of "gusto" and "disgusto" when they mean pleasure and displeasure. Do not tag gustar in situations like "me gusta el queso" (I like cheese).
* Tag espressions for congratulations, like "parabién," "albricias" with emotion bc they are social forms that express happiness. Tag "lo siento" and "pésame" as emotions bc they are social forms that express sadness
* Forms of sentir can be emotional or not. "El sentido" can mean consciousness, meaning, or one of the five senses in addition to "the feeling." Tag as emotion only when it is used as an emotion.
* "querer" mean to want, and it is usually not emotional. Don't tag querer if it's "I want a sandwich." Tag it when it means to love, as in "quiero a Celia" (I love Celia).
* "locura" can mean insanity, or it can be a metaphor for love or jealousy. Tag it as emotion when it's used to mean an excess of love or jealousy, but not when it just means plain old crazy. This is a judgment call.
* do not tag "pensar" and other verbs for thinking, or nouns like "razón"
* "admirar" in the Golden Age usually means to wonder, to be surprised, and is thus an emotion. It rarely (never?) means "to admire."
* Describing oneself as alive/dead for love is super common. Alive (forms of vivir) (Nise me da la vida--Nise gives me life) means that the speaker is happy. Being "muerto/muerta" is often a way of saying one is sad or upset. Watch for these.
* Tag references to the four bodily humors (sanguino, colérico, melancólico, flemático / blood, choler, melancholy, phlegm) as body. I'm seeing Lope talk about these very much like medical texts. Even though they are associated with emotions, for right now, body. Give them a `<subtype="humor">`
* Do tag forms of tranquility, calm, reposo, sosiego, quietud, etc when they are in an emotional context. Calm is not the absence of emotion but an emotion, for the purposes of this project. We're looking at any emotional state.