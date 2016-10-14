# Emotion tagging in poetry and prose
Our issue with emotion tagging is that the TEI `<p>` element in prose is much more permissive than verse `<l>`. We're going to use the very versatile `<rs>` element with some attributes to get at our goals with emotion
* Tag with `<rs type="emotion> nouns, verbs, adjectives, and phrases for feelings
*
Do not worry about
distinguishing among emotions. Comment <!...!> if you are not sure that what you are tagging is an emotion. We're going to be broad,
so tag the big four: happiness, sadness, fear, anger, plus subtypes (love, jealousy, melancholy, rage, gratitude, ingratitude) but
there's always going to be some subjectivity in the determination that something is expressing emotion. For metaphors for emotion, tag
it as a phrase.

Tag forms of "gusto" and "disgusto" when they mean pleasure and displeasure. 

Tag espressions for congratulations, like "parabién," "albricias" with emotion bc they are social forms that express happiness. Tag
"lo siento" and "pésame" as emotions bc they are social forms that express sadness

There might be trouble with: 
    "el sentido" (consciousness/one of the five senses/the meaning of a word--if the word is not used to indicate 
    a feeling, do not tag as emotion)

    "querer" to want--not necessarily emotional. Decide when to tag as emotion; it can mean "to love"
    
    "locura" and other mental effects--don't tag if it's not used in a metaphor for emotion, but if it's clearly
    "crazy with emotion," tag it
    
    "pensar" and other verbs for thinking, or nouns like "razón"--do not tag
    
    "admirar" usually means to wonder, to be surprised, and is thus an emotion
    
    forms of dead and alive--tag with emotion when a metaphor for emotion, and when not, don't