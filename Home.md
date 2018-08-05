# Install

```zsh
cd
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
echo ".cfg" >> .gitignore
git clone --bare git@github.com:0livier/dotfiles.git $HOME/.cfg
config config --local status.showUntrackedFiles no
```
