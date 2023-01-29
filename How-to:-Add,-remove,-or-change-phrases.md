For the time being, adding your own phrases, lists, and categories isn't drop-dead easy, but it's still very doable with a simple text editor, or your favorite Python IDE. Anything that can edit a .py will do. Open up `dicts.py`, and add or remove anything and everything you want*****, as long as it's within prompts = {} and formatted in the same manner as everything else already there (Python dictionary and list syntax). Don't forget the comma after the bracket, and to make sure curly brackets for new categories are indented the same as the name. A good IDE like PyCharm will help take care of that part automatically.

Here's an example of what it would look like to add a new sub-category and list of phrases in a simple, default text editor:

![Peek 2023-01-28 06-26](https://user-images.githubusercontent.com/122599135/215264029-a291427b-d9ed-4c5d-bab3-6b6d38599d20.gif)

Now, if you were to load up the script, you could simply type in the Template box [Clothes] and it would select a random phrase from anything within [Clothes]. In that example, there is only the list "Example", but with more lists, a random choice will be made. Typing [Example] in the Template box will pull from the "Example" list in particular.

***** Anything except for the VisAdjs, Styles, and Qualities lists. Those are tied to the [listadj], [liststy], and [listqual] keywords and you'll have to [make sure those are assigned to a list](https://github.com/526christian/AI-Image-PromptGenerator/wiki/Phrase-keywords-and-structure).