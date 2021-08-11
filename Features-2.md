# Manual goimports Support

The following demonstrates the use of the ":GoImports" command. If you don't want to have `goimports` run on save you can always run it manually using this command. In the screencast the user types some code that uses the http package. The user then runs the ":GoImports"
command and net/http is added to the imports list. The user removes the code, runs ":GoImports" and net/http is removed from the imports
list.

![Goldsmith manual goimports example](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-goimports-2.gif)

# Use :checkhealth to check Goldsmith setup

Neovim has a very useful system for checking the health of a particular plugin or system. Goldsmith takes advantage of this system by having checkhealth check the status of supported and optional plugins, LSP servers, and external tools. This screencast shows the output of running ":checkhealth goldsmith".

![Goldsmith checkhealth example](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-checkhealth-1.gif)

# Manual formatting using :GoFormat

The following screencast shows manual formatting uses two different formatters: gopls and golines. gopls does most of the work, but golines
will reformat lines that are too long (in this case the line length is set to 100). The user simply enters ":GoFormat" and the formatting
occurs. You can also set this to happen every time you save the file.

![Goldsmith goformat example](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-goformat-1.gif)

