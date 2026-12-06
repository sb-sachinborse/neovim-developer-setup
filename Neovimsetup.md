# Neovim Developer Setup

A Neovim config for **Go, Python, Java, C#/.NET, YAML, Bash and Terraform/HCL**, with Helm chart support.

- Plugin manager: **lazy.nvim**
- Language servers and formatters: **Mason**
- Syntax highlighting: **Treesitter**
- Search: **Telescope**
- Side panel: **nvim-tree**
- Status bar: **lualine** (git branch, diagnostics, LSP name)
- Completion: **blink.cmp**
- Format on save: **conform.nvim**
- Theme: **Tokyo Night** (transparent, no bold/italic)

Requires **Neovim 0.11+**.

---

## 1. Install system tools

```bash
sudo apt install -y git curl unzip gcc make ripgrep fd-find xclip nodejs npm python3-venv python3-pip
```

Runtimes for the languages you use (Mason installs the language servers, not the runtimes):

```bash
sudo apt install -y golang-go openjdk-21-jdk dotnet-sdk-8.0
```

- Java's language server needs **JDK 21 or newer**.
- If apt can't find a package on your Ubuntu version, install it from the vendor's own repo.
- For Terraform, install the `terraform` binary from HashiCorp's apt repo.

---

## 2. Back up the old config and create folders

```bash
mv ~/.config/nvim ~/.config/nvim.bak 2>/dev/null
mkdir -p ~/.config/nvim/lua/plugins ~/.config/nvim/ftplugin
```

Final layout:

```
~/.config/nvim/
├── init.lua
├── ftplugin/
│   └── java.lua
└── lua/plugins/
    ├── ui.lua
    ├── editor.lua
    └── lsp.lua
```

Save each file below at the path shown in its heading.

---

## 3. `~/.config/nvim/init.lua`

Options, keymaps and the plugin manager bootstrap.

```lua
vim.g.mapleader = " "
vim.g.maplocalleader = " "

local o = vim.opt
o.number = true
o.relativenumber = true
o.cursorline = true
o.signcolumn = "yes"
o.termguicolors = true
o.mouse = "a"
o.clipboard = "unnamedplus"
o.scrolloff = 8
o.ignorecase = true
o.smartcase = true
o.undofile = true
o.updatetime = 250
o.splitright = true
o.splitbelow = true
o.expandtab = true
o.shiftwidth = 4
o.tabstop = 4
o.smartindent = true
o.wrap = false
o.winborder = "rounded"
o.showmode = false

-- Per-language indentation
vim.api.nvim_create_autocmd("FileType", {
  pattern = { "yaml", "helm", "terraform", "terraform-vars", "hcl", "json", "lua", "sh", "bash" },
  callback = function() vim.bo.shiftwidth = 2; vim.bo.tabstop = 2 end,
})
vim.api.nvim_create_autocmd("FileType", {
  pattern = "go",
  callback = function() vim.bo.expandtab = false; vim.bo.shiftwidth = 4; vim.bo.tabstop = 4 end,
})

-- Keymaps
local map = vim.keymap.set
map("n", "<Esc>", "<cmd>nohlsearch<CR>")
map("n", "<leader>w", "<cmd>write<CR>", { desc = "Save" })
map("n", "<leader>q", "<cmd>quit<CR>", { desc = "Quit" })
map("n", "<C-h>", "<C-w>h")
map("n", "<C-j>", "<C-w>j")
map("n", "<C-k>", "<C-w>k")
map("n", "<C-l>", "<C-w>l")
map("n", "<S-l>", "<cmd>bnext<CR>")
map("n", "<S-h>", "<cmd>bprevious<CR>")
map("n", "<leader>x", "<cmd>bdelete<CR>", { desc = "Close buffer" })
map("v", "<", "<gv")
map("v", ">", ">gv")

-- Diagnostics
vim.diagnostic.config({
  virtual_text = true,
  severity_sort = true,
  float = { border = "rounded" },
})

-- Highlight yanked text briefly
vim.api.nvim_create_autocmd("TextYankPost", {
  callback = function() vim.hl.on_yank() end,
})

-- Plugin manager (lazy.nvim)
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not (vim.uv or vim.loop).fs_stat(lazypath) then
  vim.fn.system({ "git", "clone", "--filter=blob:none", "--branch=stable",
    "https://github.com/folke/lazy.nvim.git", lazypath })
end
vim.opt.rtp:prepend(lazypath)

require("lazy").setup({
  spec = { { import = "plugins" } },
  change_detection = { notify = false },
})
```

---

## 4. `~/.config/nvim/lua/plugins/ui.lua`

Theme, status bar, side panel and git signs.

```lua
return {
  {
    "folke/tokyonight.nvim",
    priority = 1000,
    config = function()
      require("tokyonight").setup({
        style = "night",
        transparent = true, -- uses the terminal background, so no frame around nvim
        styles = {
          comments = { italic = false },
          keywords = { italic = false },
          functions = {},
          variables = {},
        },
      })
      vim.cmd.colorscheme("tokyonight")
    end,
  },

  { "nvim-tree/nvim-web-devicons", lazy = true },

  {
    "nvim-lualine/lualine.nvim",
    config = function()
      local function lsp_name()
        local c = vim.lsp.get_clients({ bufnr = 0 })
        return #c > 0 and ("LSP: " .. c[1].name) or ""
      end
      require("lualine").setup({
        options = {
          theme = "tokyonight",
          globalstatus = true,
          section_separators = { left = "", right = "" },
          component_separators = "",
        },
        sections = {
          lualine_a = { "mode" },
          lualine_b = { "branch", "diff", "diagnostics" },
          lualine_c = { { "filename", path = 1 } },
          lualine_x = { lsp_name, "encoding", "filetype" },
          lualine_y = { "progress" },
          lualine_z = { "location" },
        },
      })
    end,
  },

  {
    "nvim-tree/nvim-tree.lua",
    keys = { { "<leader>e", "<cmd>NvimTreeToggle<CR>", desc = "File tree" } },
    opts = {
      view = { width = 32 },
      renderer = { group_empty = true },
      filters = { dotfiles = false },
    },
  },

  {
    "lewis6991/gitsigns.nvim",
    opts = {
      on_attach = function(buf)
        local gs = require("gitsigns")
        local m = function(l, r, d) vim.keymap.set("n", l, r, { buffer = buf, desc = d }) end
        m("]h", function() gs.nav_hunk("next") end, "Next hunk")
        m("[h", function() gs.nav_hunk("prev") end, "Prev hunk")
        m("<leader>hp", gs.preview_hunk, "Preview hunk")
        m("<leader>hb", gs.blame_line, "Blame line")
        m("<leader>hr", gs.reset_hunk, "Reset hunk")
      end,
    },
  },

  { "folke/which-key.nvim", event = "VeryLazy", opts = {} },
}
```

---

## 5. `~/.config/nvim/lua/plugins/editor.lua`

Search, syntax highlighting, completion and formatting.

```lua
return {
  {
    "nvim-telescope/telescope.nvim",
    branch = "0.1.x",
    dependencies = { "nvim-lua/plenary.nvim" },
    keys = {
      { "<leader>ff", "<cmd>Telescope find_files<CR>", desc = "Find files" },
      { "<leader>fg", "<cmd>Telescope live_grep<CR>", desc = "Grep text" },
      { "<leader>fb", "<cmd>Telescope buffers<CR>", desc = "Buffers" },
      { "<leader>fh", "<cmd>Telescope help_tags<CR>", desc = "Help" },
      { "<leader>fr", "<cmd>Telescope oldfiles<CR>", desc = "Recent files" },
      { "<leader>fd", "<cmd>Telescope diagnostics<CR>", desc = "Diagnostics" },
    },
  },

  {
    "nvim-treesitter/nvim-treesitter",
    branch = "master",
    build = ":TSUpdate",
    config = function()
      require("nvim-treesitter.configs").setup({
        ensure_installed = {
          "go", "gomod", "gosum", "gowork", "python", "java", "c_sharp",
          "yaml", "bash", "hcl", "terraform", "helm", "dockerfile", "json",
          "toml", "lua", "vim", "vimdoc", "markdown", "markdown_inline", "regex",
        },
        auto_install = true,
        highlight = { enable = true },
        indent = { enable = true },
      })
    end,
  },

  { "windwp/nvim-autopairs", event = "InsertEnter", opts = {} },

  {
    "saghen/blink.cmp",
    version = "1.*",
    dependencies = { "rafamadriz/friendly-snippets" },
    opts = {
      keymap = { preset = "enter" }, -- Enter accepts, Ctrl+n/p moves
      appearance = { nerd_font_variant = "mono" },
      completion = { documentation = { auto_show = true } },
      sources = { default = { "lsp", "path", "snippets", "buffer" } },
    },
  },

  {
    "stevearc/conform.nvim",
    event = "BufWritePre",
    keys = {
      { "<leader>cf", function() require("conform").format({ lsp_format = "fallback" }) end, desc = "Format" },
    },
    opts = {
      formatters_by_ft = {
        go = { "goimports", "gofumpt" },
        python = { "ruff_format", "ruff_organize_imports" },
        java = { "google-java-format" },
        cs = { "csharpier" },
        yaml = { "prettier" },
        json = { "prettier" },
        markdown = { "prettier" },
        sh = { "shfmt" },
        bash = { "shfmt" },
        lua = { "stylua" },
        terraform = { "terraform_fmt" },
        ["terraform-vars"] = { "terraform_fmt" },
      },
      format_on_save = { timeout_ms = 3000, lsp_format = "fallback" },
    },
  },

  -- Helm templates (so yamlls doesn't flag {{ }} as errors)
  { "towolf/vim-helm", ft = "helm" },
}
```

---

## 6. `~/.config/nvim/lua/plugins/lsp.lua`

Language servers, installed and managed by Mason.

```lua
return {
  { "mason-org/mason.nvim", opts = { ui = { border = "rounded" } } },

  { "mfussenegger/nvim-jdtls" }, -- Java (configured in ftplugin/java.lua)

  {
    "neovim/nvim-lspconfig",
    dependencies = {
      "mason-org/mason.nvim",
      "mason-org/mason-lspconfig.nvim",
      "WhoIsSethDaniel/mason-tool-installer.nvim",
      "saghen/blink.cmp",
    },
    config = function()
      vim.lsp.config("*", {
        capabilities = require("blink.cmp").get_lsp_capabilities(),
      })

      vim.lsp.config("gopls", {
        settings = { gopls = {
          gofumpt = true,
          staticcheck = true,
          analyses = { unusedparameter = true, unusedvariable = true },
        } },
      })

      vim.lsp.config("yamlls", {
        settings = { yaml = {
          keyOrdering = false,
          validate = true,
          schemaStore = { enable = true },
        } },
      })

      vim.lsp.config("lua_ls", {
        settings = { Lua = {
          diagnostics = { globals = { "vim" } },
          workspace = { checkThirdParty = false },
        } },
      })

      require("mason").setup()

      require("mason-lspconfig").setup({
        ensure_installed = {
          "gopls", "pyright", "ruff", "omnisharp", "yamlls", "bashls",
          "terraformls", "tflint", "helm_ls", "dockerls", "jsonls", "lua_ls",
        },
        automatic_enable = { exclude = { "jdtls" } }, -- jdtls is started by nvim-jdtls
      })

      require("mason-tool-installer").setup({
        ensure_installed = {
          "jdtls", "gofumpt", "goimports", "shfmt", "shellcheck",
          "prettier", "stylua", "csharpier", "google-java-format",
        },
      })

      -- Keymaps when a language server attaches
      vim.api.nvim_create_autocmd("LspAttach", {
        callback = function(ev)
          local m = function(keys, fn, desc)
            vim.keymap.set("n", keys, fn, { buffer = ev.buf, desc = desc })
          end
          m("gd", vim.lsp.buf.definition, "Go to definition")
          m("gD", vim.lsp.buf.declaration, "Go to declaration")
          m("gi", vim.lsp.buf.implementation, "Go to implementation")
          m("gr", vim.lsp.buf.references, "References")
          m("K", vim.lsp.buf.hover, "Hover docs")
          m("<leader>rn", vim.lsp.buf.rename, "Rename")
          m("<leader>ca", vim.lsp.buf.code_action, "Code action")
          m("<leader>d", vim.diagnostic.open_float, "Line diagnostics")
          m("[d", function() vim.diagnostic.jump({ count = -1 }) end, "Prev diagnostic")
          m("]d", function() vim.diagnostic.jump({ count = 1 }) end, "Next diagnostic")
        end,
      })
    end,
  },
}
```

---

## 7. `~/.config/nvim/ftplugin/java.lua`

Java needs its own launcher (`nvim-jdtls`).

```lua
local ok, jdtls = pcall(require, "jdtls")
if not ok then return end

local root = vim.fs.root(0, { "gradlew", "mvnw", "pom.xml", "build.gradle", "build.gradle.kts", ".git" })
if not root then return end

local workspace = vim.fn.stdpath("cache") .. "/jdtls/" .. vim.fs.basename(root)

jdtls.start_or_attach({
  cmd = { vim.fn.stdpath("data") .. "/mason/bin/jdtls", "-data", workspace },
  root_dir = root,
  capabilities = require("blink.cmp").get_lsp_capabilities(),
})
```

---

## 8. First launch

```bash
nvim
```

1. Wait while lazy.nvim installs the plugins, then restart `nvim` once.
2. Run `:Mason` to watch the language servers and formatters install. The first run takes a few minutes.
3. Run `:checkhealth` if something looks wrong.

---

## Keybindings

The leader key is **Space**. Press Space and wait a moment, and which-key lists the available keys.

| Action | Keys |
|---|---|
| File tree (side panel) | `Space e` |
| Find files | `Space ff` |
| Grep text | `Space fg` |
| Buffers | `Space fb` |
| Recent files | `Space fr` |
| Diagnostics list | `Space fd` |
| Go to definition | `gd` |
| Go to implementation | `gi` |
| References | `gr` |
| Hover docs | `K` |
| Rename | `Space rn` |
| Code action | `Space ca` |
| Line diagnostics | `Space d` |
| Next / previous error | `]d` / `[d` |
| Format file | `Space cf` (also runs on save) |
| Git hunk preview | `Space hp` |
| Git blame line | `Space hb` |
| Reset hunk | `Space hr` |
| Next / previous git hunk | `]h` / `[h` |
| Next / previous buffer | `Shift+L` / `Shift+H` |
| Close buffer | `Space x` |
| Move between splits | `Ctrl+h/j/k/l` |
| Save / quit | `Space w` / `Space q` |

---

## Per-language notes

| Language | Notes |
|---|---|
| **Go** | `gopls` needs `go` installed. Formatted with `goimports` and `gofumpt` on save. |
| **Python** | `pyright` finds a `.venv` in the project root, so run `python3 -m venv .venv` first. `ruff` handles linting and formatting. |
| **Java** | Open a file inside a Maven or Gradle project. The first start is slow while jdtls indexes. |
| **C# / .NET** | `omnisharp` needs the .NET SDK and a `.sln` or `.csproj` in the project. |
| **YAML** | `yamlls` validates Kubernetes, GitHub Actions, docker-compose and other schemas automatically. |
| **Helm** | Files in `templates/` use the `helm` filetype, so `{{ }}` is not flagged as an error. |
| **Bash** | `bashls` uses `shellcheck`. `shfmt` formats on save. |
| **Terraform / HCL** | `terraformls` and `tflint` run for `.tf` files. Run `terraform init` in the project to get provider completion. |

---

## Optional: remove Kitty padding while nvim is open

If you use Kitty and dislike the padding frame around Neovim, add to `~/.config/kitty/kitty.conf`:

```
allow_remote_control yes
```

Restart Kitty, then append to `~/.config/nvim/init.lua`:

```lua
-- Remove Kitty padding while nvim is open
vim.api.nvim_create_autocmd({ "VimEnter", "VimResume" }, {
  command = "silent !kitty @ set-spacing padding=0 margin=0",
})
vim.api.nvim_create_autocmd({ "VimLeave", "VimSuspend" }, {
  command = "silent !kitty @ set-spacing padding=default margin=default",
})
```

---

## Troubleshooting

- **Icons show as empty boxes:** your terminal font must be a Nerd Font (for example FiraCode Nerd Font).
- **A language server fails to install:** open `:Mason` and read the error, then check that the runtime (`go`, `node`, `dotnet`, `java`) is installed.
- **Plugin errors after an update:** run `:Lazy sync`, then restart `nvim`.
- **Start over:** `rm -rf ~/.config/nvim ~/.local/share/nvim ~/.local/state/nvim ~/.cache/nvim`, then restore from `~/.config/nvim.bak` if you want your old config back.

---

## Optional extras

- `nvim-dap` for debugging
- `lazygit.nvim` for a git UI
- `toggleterm.nvim` for a terminal inside nvim
