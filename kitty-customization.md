# Kitty Terminal Customization (Ubuntu)

A complete Kitty setup with a Nerd Font, Tokyo Night colors, pure white text, a two-line Starship prompt with git info, powerline tab bar, splits, copy/paste shortcuts and Kali-style syntax colors in bash.

What you get:

- Kitty with a Nerd Font and a navy theme
- Starship prompt: Ubuntu icon, folder, git branch and status, tool versions, kubectl context
- Pure `#FFFFFF` text and white directories in `ls`
- No bold or italic in terminal text
- Tab bar at the bottom (powerline style)
- Splits, tabs and a developer session layout
- ble.sh for syntax highlighting and history suggestions in bash

---

## 1. Install the Nerd Font

```bash
sudo apt install -y curl unzip fontconfig git
mkdir -p ~/.local/share/fonts && cd ~/.local/share/fonts
curl -fLO https://github.com/ryanoasis/nerd-fonts/releases/latest/download/FiraCode.zip
unzip -o FiraCode.zip && rm FiraCode.zip
fc-cache -fv && cd ~
fc-list | grep -i "firacode nerd" | head -3
```

If the last command prints nothing, the font did not install. Check the exact family names:

```bash
kitty +list-fonts | grep -i "fira.*nerd"
```

Use the plain **FiraCode Nerd Font** name, not the `Mono` or `Propo` variants. The Mono variant squeezes icons into one cell, which makes them look small.

---

## 2. Kitty config

Kitty reads `~/.config/kitty/kitty.conf`. Lines starting with `#` are comments, and **the last matching line wins**, so you can always override a setting by appending a new one.

Back up the current file, then write a clean config:

```bash
mkdir -p ~/.config/kitty
cp ~/.config/kitty/kitty.conf ~/.config/kitty/kitty.conf.bak 2>/dev/null
cat > ~/.config/kitty/kitty.conf << 'EOF'
# ---------- Font ----------
font_family      FiraCode Nerd Font
bold_font        auto
italic_font      family="FiraCode Nerd Font" style="Regular"
bold_italic_font family="FiraCode Nerd Font" style="Regular"
font_size        14.0

# ---------- Colors (Tokyo Night style, pure white text) ----------
background            #1a1b26
foreground            #ffffff
cursor                #c0caf5
selection_background  #33467c
selection_foreground  #ffffff

color0  #15161e
color1  #f7768e
color2  #9ece6a
color3  #e0af68
color4  #7aa2f7
color5  #bb9af7
color6  #7dcfff
color7  #ffffff
color8  #414868
color9  #f7768e
color10 #9ece6a
color11 #e0af68
color12 #7aa2f7
color13 #bb9af7
color14 #7dcfff
color15 #ffffff

# ---------- Window ----------
window_padding_width 12 16
background_opacity   0.95
hide_window_decorations no

# ---------- Tab bar (bottom, powerline) ----------
tab_bar_edge            bottom
tab_bar_style           powerline
powerline_style         round
tab_bar_min_tabs        1
tab_bar_background      #ffffff
active_tab_background   #1a1b26
active_tab_foreground   #ffffff
inactive_tab_background #d8d8d8
inactive_tab_foreground #000000
active_tab_font_style   bold
inactive_tab_font_style bold

# ---------- Copy and paste ----------
copy_on_select clipboard
mouse_map right press ungrabbed paste_from_clipboard
map ctrl+c copy_or_interrupt
map ctrl+v paste_from_clipboard

# ---------- Splits and tabs ----------
enabled_layouts splits,stack
map f5 launch --location=vsplit --cwd=current
map f6 launch --location=hsplit --cwd=current
map alt+left  neighboring_window left
map alt+right neighboring_window right
map alt+up    neighboring_window up
map alt+down  neighboring_window down
map ctrl+shift+z toggle_layout stack
map ctrl+shift+t new_tab_with_cwd

# ---------- Remote control (needed for the nvim padding trick) ----------
allow_remote_control yes
EOF
```

Press **Ctrl+Shift+F5** to reload, or close Kitty fully and reopen it. Font, window decoration and remote control options need a full restart.

If you paste a multi-line block into a shell running ble.sh (section 6), the prompt shows `-- MULTILINE --`. Press **Ctrl+J** to run it.

---

## 3. Starship prompt

### Install

```bash
curl -sS https://starship.rs/install.sh | sh
echo 'eval "$(starship init bash)"' >> ~/.bashrc
```

### Developer config

Two-line prompt with corner lines, Ubuntu icon, folder icon, git branch and status, language versions (shown only inside matching projects), kubectl context and command duration. No bold.

```bash
cat > ~/.config/starship.toml << 'EOF'
add_newline = true
command_timeout = 1000

format = """
[╭─](green)$os$directory$git_branch$git_state$git_status$kubernetes$python$nodejs$golang$rust$docker_context$cmd_duration
[╰─](green)$character"""

[os]
disabled = false
format = "[$symbol]($style)"
style = "white"

[os.symbols]
Ubuntu = "\uf31b  "

[directory]
format = "[\uf07c  $path]($style) "
style = "#FFFFFF"
truncation_length = 3
truncate_to_repo = false

[git_branch]
symbol = "\ue0a0 "
format = "[$symbol$branch]($style) "
style = "purple"

[git_state]
format = "[\\($state( $progress_current/$progress_total)\\)]($style) "
style = "yellow"

[git_status]
format = "([$all_status$ahead_behind]($style) )"
style = "yellow"
conflicted = "=${count}"
ahead = "⇡${count}"
behind = "⇣${count}"
diverged = "⇕⇡${ahead_count}⇣${behind_count}"
untracked = "?${count}"
stashed = "*${count}"
modified = "!${count}"
staged = "+${count}"
renamed = "»${count}"
deleted = "✘${count}"

[kubernetes]
disabled = false
format = "[☸ $context(/$namespace)]($style) "
style = "blue"

[python]
symbol = "\ue73c "
format = "[$symbol$version( \\($virtualenv\\))]($style) "
style = "yellow"

[nodejs]
symbol = "\ue718 "
format = "[$symbol$version]($style) "
style = "green"

[golang]
symbol = "\ue627 "
format = "[$symbol$version]($style) "
style = "cyan"

[rust]
symbol = "\ue7a8 "
format = "[$symbol$version]($style) "
style = "red"

[docker_context]
symbol = "\uf308 "
format = "[$symbol$context]($style) "
style = "blue"

[cmd_duration]
min_time = 2000
format = "[took $duration]($style) "
style = "yellow"

[character]
success_symbol = "[❯](green)"
error_symbol = "[❯](red)"
EOF
```

Starship reads this file on every prompt, so there is no need to reload.

### What the prompt shows

| Part | Meaning |
|---|---|
| `main` | Current git branch |
| `!2` | 2 modified files |
| `?1` | 1 untracked file |
| `+1` | 1 staged file |
| `⇡1` / `⇣1` | Commits ahead of or behind the remote |
| `*1` | 1 stash |
| `=1` | Merge conflict |
| `☸ context/namespace` | Active kubectl context |
| Python, Node, Go, Rust versions | Appear only in matching project folders |
| `took 5s` | Shown when the last command ran longer than 2 seconds |
| Red `❯` | The last command failed |

### Optional: Kali-style prompt

```
┌──(cypher㉿cypher-A320M-S2H)-[~/project]
└─$
```

```bash
cp ~/.config/starship.toml ~/.config/starship.toml.bak
cat > ~/.config/starship.toml << 'EOF'
add_newline = true

format = """
[┌──(](blue)$username[㉿](cyan)$hostname[)-\\[](blue)$directory[\\]](blue)$git_branch$git_status
[└─](blue)$character"""

[username]
show_always = true
format = "[$user]($style)"
style_user = "cyan"
style_root = "red"

[hostname]
ssh_only = false
format = "[$hostname]($style)"
style = "cyan"

[directory]
format = "[$path](white)"
truncation_length = 3

[git_branch]
format = " [$branch](purple)"

[git_status]
format = "([ $all_status$ahead_behind](yellow))"

[character]
success_symbol = "[\\$](cyan)"
error_symbol = "[\\$](red)"
EOF
```

Restore the developer config with `cp ~/.config/starship.toml.bak ~/.config/starship.toml`.

---

## 4. Pure white directories in `ls`

Directory colors come from `LS_COLORS`, not from Kitty. This sets true `#FFFFFF` with no bold, using a 24-bit color code:

```bash
cat >> ~/.bashrc << 'EOF'

# ls colors: pure white dirs, no bold
export LS_COLORS="$LS_COLORS:di=0;38;2;255;255;255:ln=0;36:ex=0;32:ow=0;38;2;255;255;255:tw=0;38;2;255;255;255:st=0;38;2;255;255;255"
alias ls='ls --color=auto'
alias grep='grep --color=auto'
alias diff='diff --color=auto'
EOF
source ~/.bashrc
```

Optionally enable git colors:

```bash
git config --global color.ui auto
```

---

## 5. Where `.bashrc` lives

`~/.bashrc` is `/home/<your user>/.bashrc`. It is a hidden file, so use `ls -a ~` or press **Ctrl+H** in the file manager. Kitty starts your default shell, and bash reads `.bashrc` automatically, so there is no need to load it from `kitty.conf`. Never put `source ~/.bashrc` in `kitty.conf`, because it is not a shell script.

Check that Starship is loaded in Kitty:

```bash
echo $STARSHIP_SHELL
```

It should print `bash`. If the prompt does not show up, add `shell bash --login` to `kitty.conf` and make sure `~/.profile` loads `.bashrc`:

```bash
grep bashrc ~/.profile
```

---

## 6. Syntax highlighting in bash (ble.sh)

Bash has no highlighting built in. **ble.sh** colors valid commands, options and errors as you type, and adds history suggestions.

```bash
sudo apt install -y git make gawk
git clone --recursive --depth 1 --shallow-submodules https://github.com/akinomyoga/ble.sh.git /tmp/ble.sh
make -C /tmp/ble.sh install PREFIX=~/.local
```

Add one line at the **very top** of `~/.bashrc` and one at the **very bottom**, after the `starship init` line:

```bash
sed -i '1i source -- ~/.local/share/blesh/ble.sh --attach=none' ~/.bashrc
echo '[[ ${BLE_VERSION-} ]] && ble-attach' >> ~/.bashrc
```

### Kali-style colors

```bash
cat > ~/.blerc << 'EOF'
# Kali-style syntax colors
ble-face command_builtin=fg=green
ble-face command_file=fg=green
ble-face command_alias=fg=green
ble-face command_function=fg=green
ble-face command_keyword=fg=cyan
ble-face command_directory=fg=green,underline
ble-face argument_option=fg=magenta
ble-face argument_error=fg=red
ble-face syntax_error=fg=red
ble-face syntax_quoted=fg=yellow
ble-face syntax_varname=fg=magenta
ble-face varname_expr=fg=magenta
ble-face syntax_expr=fg=blue
ble-face syntax_delimiter=fg=blue
ble-face syntax_history_expansion=fg=blue
ble-face filename_directory=fg=green,underline
ble-face syntax_comment=fg=#7a7a7a
ble-face auto_complete=fg=#7a7a7a
EOF
```

Open a new Kitty window, because ble.sh reads `.blerc` only at startup.

| Typed | Color |
|---|---|
| Valid commands (`git`, `ls`) | Green |
| Keywords (`if`, `for`) | Cyan |
| Options (`-l`, `--version`) | Magenta |
| Quoted strings | Yellow |
| Variables (`$HOME`) | Magenta |
| Pipes, redirects, `&&` | Blue |
| Unknown commands and errors | Red |
| Existing folders | Green, underlined |
| Plain arguments | White (from `foreground #ffffff`) |

### Notes

- **The `-- MULTILINE --` message:** ble.sh holds a pasted multi-line command (such as a `cat << EOF` block) in the editor. Press **Ctrl+J** to run it.
- **Make everything you type white:** set every `ble-face` line to `fg=#ffffff`. This removes all highlighting.
- **Remove ble.sh completely:**
  ```bash
  sed -i '/blesh\/ble.sh/d;/ble-attach/d' ~/.bashrc
  rm -f ~/.blerc
  ```
- Colors apply only to what you type. Output from programs keeps its own colors.

---

## 7. Option reference

### Icon size

Icons are drawn the size of one text cell, or two cells when followed by a space. To make them bigger:

- Use the plain Nerd Font (not Mono) and keep a space after each icon, as the Starship config does.
- Raise `font_size`, which scales text and icons together.
- Adjust live with **Ctrl+Shift+=**, **Ctrl+Shift+-** and reset with **Ctrl+Shift+Backspace**.
- Do not set `narrow_symbols`, because it forces icons to stay one cell wide.

### Window padding

```
window_padding_width 12            # all sides
window_padding_width 10 20         # vertical, horizontal
window_padding_width 10 20 5 20    # top, right, bottom, left
window_padding_width 0             # none
```

### Tab bar

| Option | Purpose |
|---|---|
| `tab_bar_edge bottom` | Place the bar at the top or bottom |
| `tab_bar_style` | `powerline`, `fade`, `slant`, `separator`, `hidden` |
| `powerline_style` | `round`, `angled` or `slanted` when using powerline |
| `tab_bar_min_tabs 1` | Show the bar even with one tab |
| `tab_bar_background` | Color of the strip behind the tabs |
| `active_tab_background` | Color of the current tab |
| `inactive_tab_background` | Color of the other tabs |
| `tab_bar_margin_height 6.0 6.0` | Space above and below the bar |
| `tab_bar_margin_width 8.0` | Space left and right of the bar |
| `tab_title_template " {index}: {title} "` | Tab title format and inner spacing |

The powerline shape is drawn in the tab's background color. If the tab and the bar are the same color, the shape is invisible, so use different colors for the active tab, the inactive tabs and the bar.

For a flat bar without rounded ends, use:

```
tab_bar_style separator
tab_separator ""
```

The bar height always follows the text row height, so raising `font_size` makes it taller.

### VS Code style bar (blue)

```
tab_bar_style           separator
tab_separator           ""
tab_bar_background      #007acc
active_tab_background   #005f9e
active_tab_foreground   #ffffff
inactive_tab_background #007acc
inactive_tab_foreground #cce4f5
```

### Background ideas

| Look | Hex |
|---|---|
| Tokyo Night navy | `#1a1b26` |
| Darker navy | `#16161e` |
| GitHub dark | `#0d1117` |
| Pure black | `#000000` |
| Dracula | `#282a36` |
| Monokai olive | `#272822` |
| Catppuccin Mocha | `#1e1e2e` |
| Dark gray | `#1c1c1c` |

Kitty also ships a theme browser:

```bash
kitty +kitten themes
```

### Bold and italic

- `bold_font auto` lets bold text render bold. Setting `bold_font` to the regular font name stops Kitty from drawing bold in the terminal, but it also makes the tab bar text look regular.
- `active_tab_font_style normal` and `inactive_tab_font_style normal` remove bold and italic from tab titles.
- If the font still looks heavy, select the **Regular** style of the font, not Bold or Medium.

### Title bar and close button

```
hide_window_decorations no
```

If the bar is still missing on GNOME with Wayland, force X11:

```
linux_display_server x11
```

Restart Kitty after changing either option. Without a title bar, **Alt+F4** closes the window, **Ctrl+Shift+W** closes a pane or tab, and **Alt+drag** moves the window.

### Transparency and background image

```
background_opacity 0.90

background_image /home/cypher/Pictures/wallpaper.png
background_image_layout scaled
background_tint 0.9
```

---

## 8. Shortcuts

| Action | Shortcut |
|---|---|
| Copy | **Ctrl+C** with text selected, or **Ctrl+Shift+C** |
| Paste | **Ctrl+V**, **Ctrl+Shift+V**, or right-click |
| Interrupt a program | **Ctrl+C** with nothing selected |
| Split left/right | **F5** |
| Split top/bottom | **F6** |
| Move between panes | **Alt+arrows** |
| Resize a pane | **Ctrl+Shift+R**, then arrows, then Esc |
| Zoom or unzoom a pane | **Ctrl+Shift+Z** |
| Close a pane or tab | **Ctrl+Shift+W** |
| New tab in the current folder | **Ctrl+Shift+T** |
| Next / previous tab | **Ctrl+Shift+Right / Left** |
| Jump to tab 1 to 9 | **Ctrl+Shift+1 to 9** |
| Reload config | **Ctrl+Shift+F5** |
| Bigger / smaller font | **Ctrl+Shift+=** / **Ctrl+Shift+-** |

If copy and paste do not work with the mouse: selecting text copies it automatically (`copy_on_select`), middle-click pastes it, and **Shift+drag** selects text inside programs that capture the mouse, such as vim or tmux.

---

## 9. Developer layout (session file)

Opens a file browser panel on the left, with a main pane and a run pane on the right.

```bash
sudo apt install -y ranger
cat > ~/.config/kitty/dev.session << 'EOF'
layout splits
cd ~/project
launch --title files ranger
launch --location=vsplit --title main
launch --location=hsplit --title run
EOF
```

Start it:

```bash
kitty --session ~/.config/kitty/dev.session
```

To load it on every launch, add `startup_session ~/.config/kitty/dev.session` to `kitty.conf`.

Other useful side-panel tools: `broot` (file tree with search), `lazygit` (git UI), and `watch -n2 git status -sb` (live git status).

`kitten panel` is a desktop panel (like a dock), not an in-terminal sidebar. It needs a Wayland compositor with layer-shell support, which GNOME does not have.

---

## 10. Neovim padding fix

Vim and Neovim paint their own background, so Kitty's padding can look like a frame. This removes the padding while the editor is open and restores it on exit. It needs `allow_remote_control yes` in `kitty.conf` (already included above) and a full Kitty restart.

**Neovim** (`~/.config/nvim/init.lua`):

```lua
vim.api.nvim_create_autocmd({ "VimEnter", "VimResume" }, {
  command = "silent !kitty @ set-spacing padding=0 margin=0",
})
vim.api.nvim_create_autocmd({ "VimLeave", "VimSuspend" }, {
  command = "silent !kitty @ set-spacing padding=default margin=default",
})
```

**Vim** (`~/.vimrc`):

```vim
autocmd VimEnter,VimResume * silent !kitty @ set-spacing padding=0 margin=0
autocmd VimLeave,VimSuspend * silent !kitty @ set-spacing padding=default margin=default
```

Or just set `window_padding_width 0` in `kitty.conf` to remove padding everywhere.

---

## 11. Troubleshooting

| Problem | Fix |
|---|---|
| Icons show as empty boxes | The Nerd Font is not applied. Check `fc-list \| grep -i "firacode nerd"` and set `font_family` in `kitty.conf`. Restart Kitty. |
| Icons too small | Use the plain Nerd Font (not Mono), keep a space after icons, raise `font_size`. |
| A setting has no effect | The last matching line wins. Find duplicates with `grep -n "option_name" ~/.config/kitty/kitty.conf`. |
| Tab bar shows white end blocks | Remove `tab_bar_style powerline`, or give the tabs a different color from the bar. |
| Highlight colors gone | Check `~/.blerc`. If every `ble-face` is `fg=#ffffff`, restore the Kali-style colors from section 6. |
| Pasted block does not run | ble.sh is waiting. Press **Ctrl+J**. |
| Prompt missing in Kitty | Check `echo $STARSHIP_SHELL`, then `shell bash --login` in `kitty.conf`. |
| Kitty fails to start after an edit | Restore the backup: `cp ~/.config/kitty/kitty.conf.bak ~/.config/kitty/kitty.conf` |

### Undo everything

```bash
# Kitty config
rm -rf ~/.config/kitty

# Starship
rm -f ~/.config/starship.toml
sed -i '/starship init bash/d' ~/.bashrc

# ble.sh
sed -i '/blesh\/ble.sh/d;/ble-attach/d' ~/.bashrc
rm -rf ~/.blerc ~/.local/share/blesh

# Nerd Font
rm -f ~/.local/share/fonts/*FiraCode*
fc-cache -fv
```
