1. Open Terminal

```shell
    $ mkdir .ssh; chmod 700 .ssh; cp $SSH_KEY_DIR/id_ed25519* .ssh;chmod 600 .ssh/id_ed25519
    $ eval `ssh-agent`; ssh-add ~/.ssh/id_rsa
    $ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    $ brew install wget node coreutils grep git libxml2 gpg enscript gnu-tar findutils python@3 ripgrep qsv pipx xan glow miller uv gnu-sed pandoc typst
    $ brew install --cask iterm2 macvim mactex hammerspoon
    $ mkdir projects; cd projects; git clone git@github.com:jemiahlee/dotfiles; git clone git@github.com:jemiahlee/dotfiles-private; cd dotfiles; ./install.sh
    $ chsh     # follow prompts to use /bin/bash
    $ pipx install termgraph
```

2. close Terminal, never use it again.
3. Browser: [Chrome](https://www.google.com/chrome/browser/desktop/)
4. Clipboard tool - [Flycut](https://itunes.apple.com/us/app/flycut-clipboard-manager/id442160987?mt=12) (Free)
5. Screensavers, if you care about that kind of thing: [xscreensaver](https://www.jwz.org/xscreensaver/download.html)
6. Install RVM (Ruby version manager):

        gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
        \curl -sSL https://get.rvm.io | bash -s stable
        rvm install ruby-2.7.2

7. Start Flycut, make sure that it starts at login (in preferences)
8. Start sizeup, make sure that it starts at login (in preferences)
9. Start hammerspoon, configure it to start at login.
10. Install [PySol FC](https://sourceforge.net/projects/pysolfc/files/PySolFC/PySolFC-2.20.0/PySolFC_2.20.0.dmg/download) to have something to do.
11. Install [LiceCap](https://www.cockos.com/licecap/) for screen capture into GIFs.
12. Turn off text replacement

```shell
    $ defaults write -g WebAutomaticTextReplacementEnabled -bool false
```
13. Turn off window maximization when dragging to the top of the screen. `System settings -> Desktop & Dock -> uncheck Drag windows to menu bar to fill screen`