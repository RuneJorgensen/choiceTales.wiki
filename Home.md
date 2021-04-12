Welcome to the choiceTales wiki!


ChoiceTales is a small api in the spirit of choose-your-own-adventure books.
ChoiceTales is a RestApi (when it's more finished), meaning that on every section you turn to, you will be presented with your next viable sections to go to (choices). 

The difficult part is the state holding. So for each choice you make, the api should update your state. The state decides which choices are valid on each section. 
Choices should be described anywhere in the section, that the author wants them (inline). A choice contains some text and an id for which sections to turn to. I'm not sure how it should be marked in the text, since the text will be html (served in json). 
I'm thinking that filters will let users of the api decide if they want choices placed inline, or just the id's, when getting sections. 

When it's more mature, the api should have testing capabilities to sanity check any new choices you create. I'm envisioning a full run through of all choices, checking for loops and unreachable sections.


Inspiration: Legendary Kingdoms, Sword & Sorcery, etc.