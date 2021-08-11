# Codelens Support

The following demonstrates the basic codelens support that Goldsmith has. You will notice at the top of the file there is some virtual
text that says, "Toggle GC Annotation Details". This is a "codelens". The user, on the line with the codelens, then types ":GoCodeLensRun"
to run that lens. You will then notice that various details about what variables would escape to the heap, inlining, and other things, appear as virtual text.  The user then types ":GoCodeLensRun" again to turn off the lens. The user types ":GoCodeLensOff" to turn off the code lens
virtual text completely.

![Goldsmith Codelens example](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-codelens-1.gif)