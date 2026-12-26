# Terminal setup (macOS, Apple Silicon)

Ghostty, Starship and zsh. `install.sh` at the repo root does not install these; follow the steps below.

## Install

Run from the repo root. Existing files are backed up first.

```bash
brew bundle --file terminal/Brewfile

ghostty_dir="$HOME/Library/Application Support/com.mitchellh.ghostty"
mkdir -p "$ghostty_dir" ~/.config
ts=$(date +%Y%m%d-%H%M%S)
for f in "$ghostty_dir/config.ghostty" ~/.config/starship.toml ~/.zshrc; do
  [ -f "$f" ] && cp "$f" "$f.bak-$ts"
done

cp terminal/config.ghostty "$ghostty_dir/config.ghostty"
cp terminal/starship.toml ~/.config/starship.toml
cp terminal/zshrc ~/.zshrc
```

For `delta`, copy the settings into your global git config:

```bash
git config --file terminal/gitconfig-delta --list | while IFS='=' read -r key value; do
  git config --global "$key" "$value"
done
```

Quit Ghostty (⌘Q) and reopen it.

## Notes

- To make Ghostty the default: **Ghostty → Make Ghostty the Default Terminal**.
- Ctrl+\` opens the quick terminal; macOS asks for Accessibility access.
- Python is managed with `uv`.
- `direnv` runs a project's `.envrc` only after `direnv allow`. Read the file first.
