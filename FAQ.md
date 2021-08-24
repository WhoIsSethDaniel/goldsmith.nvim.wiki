# X isn't working like I think it should. Have I found a bug? Is this intended?

Please ask questions [here](https://github.com/WhoIsSethDaniel/goldsmith.nvim/discussions). Often it is best to start off asking a question and, if it is discovered to be a bug, file a bug report.
To file a bug report go [here](https://github.com/WhoIsSethDaniel/goldsmith.nvim/issues).

# I have a feature request.

Please submit feature requests [here](https://github.com/WhoIsSethDaniel/goldsmith.nvim/discussions).

# Why no debugging? What should be used for debugging?

There are good options for debugging already and there is little reason to add bespoke debugging to Goldsmith. If there is an interesting way to integrate Goldsmith with any debugging plugin then there is interest in doing it.

Two good options for debugging Go code are:
* [nvim-dap](https://github.com/mfussenegger/nvim-dap)
* [vimspector](https://github.com/puremourning/vimspector)

# :checkhealth mentions vim-test and vim-ultest, but Goldsmith uses neither. What gives?

It is intended for Goldsmith to integrate in some way with these two testing plugins and for the current :GoTest to be a frontend to one or the other. This is being worked on, but slowly.

# :checkhealth mentions a plugin named FixCursorHold. Why do I need this?

There is a bug in recent Neovim (see [here](https://github.com/neovim/neovim/issues/12587)) that affects the CursorHold and CursorHoldI events. Goldsmith makes use of these events and if they are broken some of Goldsmith
will not work as intended. This plugin fixes this problem. 

# Goldsmith does not change directory to my project's root. Why not?

There are a number of very good plugins that do this already. Two that come to mind:
* [vim-rooter](https://github.com/airblade/vim-rooter)
* [project.nvim](https://github.com/ahmedkhalf/project.nvim)

# Auto-completion does not work / There is no auto-completion / There is no method completion / There are no suggestions

You can set completion.omni=true in your Goldsmith configuration. This is not actually recommended unless you like the built-in Neovim completion.

Instead you may want to install a completion plugin. Some suggestions are:
* [nvim-compe](https://github.com/hrsh7th/nvim-compe)
* [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)
