### Reference:
https://developer.atlassian.com/blog/2016/02/best-way-to-store-dotfiles-git-bare-repo/

### Start here:
```
git clone --bare https://github.com/fgervais/dotfiles.git $HOME/.cfg
alias config='/usr/bin/git --git-dir=$HOME/.cfg/ --work-tree=$HOME'
```
=> rename/backup .files

```
config checkout
config config --local status.showUntrackedFiles no
```