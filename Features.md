# Codelens Support

The following demonstrates the basic codelens support that Goldsmith has. You will notice at the top of the file there is some virtual
text that says, "Toggle GC Annotation Details". This is a "codelens". The user, on the line with the codelens, then enters ":GoCodeLensRun"
to run that lens. You will then notice that various details about what variables would escape to the heap, inlining, and other things, appear as virtual text.  The user then enters ":GoCodeLensRun" again to turn off the lens. The user enters ":GoCodeLensOff" to turn off the code lens virtual text completely.

![Goldsmith Codelens example](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-codelens-1.gif)

# Go Module Check-for-updates

The following demonstrates the basic go.mod support that Goldsmith has. Codelens support will also allow you to do this using the 
:CodeLens* commands, but for this demo the codelens support is turned off. The user will enter ":GoModCheck" and virtual text will appear
that will show which packages are out-of-date. The user will move up and down the list of packages to show that a code action is available
for each of the needs-to-be-updated packages. Running the code action will update the package.

![Goldsmith Go module update example](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-modcheck-1.gif)

# Run goimports on save

The following shows Goldsmith instructing gopls to run goimports when the file is being saved. You can see the user add something 
to the code from the http package. Upon save the imports line us updated to include the net/http package.

![Goldsmith goimports on save exmample](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-goimports-1.gif)

# Symbol Highlighting

The following shows Goldsmith's ability to highlight the symbol underneath the cursor. This can be turned on by default, but for this demo
it is turned off until the user enters ":GoSymHighlightOn" and you see that, as the user moves around, the symbol under the cursor is 
highlighted throughout the code. (sorry for the poor highlighting, the theme being used only underlines the symbol.) When the user enters
":GoSymHighlightOff" the symbol highlighting is turned off.

![Goldsmith symbol highlighting](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-symhighlight-1.gif)

# Documentation and Help

The following shows Goldsmith's :GoDoc and :GoHelp commands. First the user enters ":GoDoc" and uses tab-completion to find the "io" package and then uses tab-completion to find the "ReadFull" method. A window appears with the documentation for io.ReadFull. The user then enters ":GoHelp" and uses tab-completion to find the "environment" topic. The help window changes to show the help page about the environment.

![Goldsmith help and documentation](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-help-1.gif)


[GO TO PAGE 2  --->](https://github.com/WhoIsSethDaniel/goldsmith.nvim/wiki/Features-2)
