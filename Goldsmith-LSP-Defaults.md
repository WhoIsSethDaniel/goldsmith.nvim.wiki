When Goldsmith configures your LSP servers it sets many fields that are passed on to lspconfig. Each of these may be overridden by the user. What fields are set and what values are used for each field?  The following is a list of each field and a description of the value set for each field.

# filetypes
Sets the filetypes that should trigger starting a particular server (or servers). 
For gopls this field is set to 'go' and 'gomod'.
For null-ls this field is set to 'go' for the go-related linters and formatters.

# flags
Pass extra flags to lspconfig for the given server.
For gopls this field is set to:
```lua
{
  debounce_text_changes = 500
}
```

# settings
For gopls this is the gopls specific configuration. Goldsmith will set a number of defaults or will add some things to a provided configuration. If there are conflicts between the user configuration and the settings Goldsmith wants to set the user configuration wins.
Some of the settings Goldsmith will set are dependent on the version of gopls. The following is what will be set for version 0.7.1:
```lua
{ 
  diagnosticsDelay = '500ms',                                                                                                                                                                                               
  experimentalPostfixCompletions = true,                                                                                                                                                                                                           
  experimentalUseInvalidMetadata = true,
  gofumpt = true,                                                                                                                                                                                                                                                               
  staticcheck = true,                                                                                                                                                                                                                                                           
  usePlaceholders = true,                                                                                                                                                                                                                                                       
  codelenses = {                                                                                                                                                                                                                                                                     
    gc_details = true,                                                                                                                                                                                                                                                          
  },     
}
```

# root_dir
For gopls this is set to 
```lua
require('lspconfig.util').root_pattern('go.work', 'go.mod', '.git') or require('lspconfig.util').path.dirname(fname)
```

# capabilities
A default set of capabilities is set using vim.lsp.protocol.make_client_capabilities(). 
capabilities.textDocument.completion.completionItem.snippetSupport is set to true. This must be set if you want to use postfix completions.

# on_attach
For all servers that Goldsmith supports a default on_attach function will be provided. It is, essentially, the on_attach function described in the lspconfig documentation.
```lua
local on_attach = function(client, bufnr)
  local opts = { noremap = true, silent = true }
  vim.api.nvim_buf_set_keymap(bufnr, 'n', 'gd', '<Cmd>lua vim.lsp.buf.definition()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', 'K', '<Cmd>lua vim.lsp.buf.hover()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', 'gi', '<cmd>lua vim.lsp.buf.implementation()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '<C-k>', '<cmd>lua vim.lsp.buf.signature_help()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '<leader>wa', '<cmd>lua vim.lsp.buf.add_workspace_folder()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '<leader>wr', '<cmd>lua vim.lsp.buf.remove_workspace_folder()<CR>', opts)
  vim.api.nvim_buf_set_keymap(
    bufnr,
    'n',
    '<leader>wl',
    '<cmd>lua print(vim.inspect(vim.lsp.buf.list_workspace_folders()))<CR>',
    opts
  )
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '<leader>D', '<cmd>lua vim.lsp.buf.type_definition()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '<leader>rn', '<cmd>lua vim.lsp.buf.rename()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', 'gr', '<cmd>lua vim.lsp.buf.references()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '<leader>ca', '<cmd>lua vim.lsp.buf.code_action()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '<leader>e', '<cmd>lua vim.lsp.diagnostic.show_line_diagnostics()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '[d', '<cmd>lua vim.lsp.diagnostic.goto_prev()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', ']d', '<cmd>lua vim.lsp.diagnostic.goto_next()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '<leader>q', '<cmd>lua vim.lsp.diagnostic.set_loclist()<CR>', opts)
  vim.api.nvim_buf_set_keymap(bufnr, 'n', '<leader>f', '<cmd>lua vim.lsp.buf.formatting_seq_sync()<CR>', opts)
end
```
Please read about the set_buffer_mappings() function in the Goldsmith vim help documentation (:h goldsmith-set_buffer_mappings()).
