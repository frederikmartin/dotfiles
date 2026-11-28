# Dotfiles

## Requirements

- macOS on Apple Silicon. The files use the Homebrew path `/opt/homebrew`.
- The Xcode Command Line Tools. Dotbot needs `git` and `python3`. The Neovim plugins and the tree-sitter parsers need `make` and a C compiler.

## Setup

Dotfiles uses [Dotbot](https://github.com/anishathalye/dotbot) to link the files. Do the steps in this order.

1. Install the Xcode Command Line Tools:

   ```sh
   xcode-select --install
   ```

2. Install [Homebrew](https://brew.sh).

3. Install the packages:

   ```sh
   brew install asdf fzf gh git gnupg lazydocker lazygit neovim pinentry-mac ripgrep tmux tree-sitter-cli zoxide zsh
   brew install --cask ghostty nikitabobko/tap/aerospace
   ```

4. Clone the repository and link the files:

   ```sh
   git clone git@github.com:frederikmartin/dotfiles.git ~/dev/dotfiles
   cd ~/dev/dotfiles
   ./install
   ```

5. Install oh-my-zsh and the `zsh-autosuggestions` plugin. Use `--keep-zshrc`, because the installer replaces `~/.zshrc` without it:

   ```sh
   sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended --keep-zshrc
   git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
   ```

6. Add the asdf plugins, then install the versions from `~/.tool-versions`:

   ```sh
   asdf plugin add direnv https://github.com/asdf-community/asdf-direnv.git
   asdf plugin add golang https://github.com/kennyp/asdf-golang.git
   asdf plugin add java https://github.com/halcyon/asdf-java.git
   asdf plugin add nodejs https://github.com/asdf-vm/asdf-nodejs.git
   asdf plugin add pnpm https://github.com/jonathanmorley/asdf-pnpm.git
   asdf plugin add python https://github.com/danhper/asdf-python.git
   cd ~ && asdf install
   ```

   The Java install asks for your password. `asdfrc` makes asdf link the JDK into `/Library/Java/JavaVirtualMachines`.

7. Open Neovim and run `:Lazy restore`. Lazy installs the plugin versions from `nvim/lazy-lock.json`.

8. Import your GnuPG key. Git signs all commits, and the repository contains no keys.

## Optional tools

The shell configuration adds these tools to `PATH` or loads them if they exist. The shell starts without them:

- Rust (`rustup`)
- Rancher Desktop
- Google Cloud SDK
- Flutter and the Android SDK
- `pipx`
- opencode

## License

See [LICENSE](./LICENSE) file.
