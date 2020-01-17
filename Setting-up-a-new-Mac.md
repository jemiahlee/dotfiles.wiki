

1. Browser: [Chrome](https://www.google.com/chrome/browser/desktop/)
  - [JSON Viewer](https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh)
  - [DHC REST Client](https://chrome.google.com/webstore/detail/dhc-rest-client/aejoelaoggembcahagimdiliamlcdmfm)
  - [JIRA link maker](https://github.com/jemiahlee/jira-link-extension) (clone or fork this, and then import it locally as a dev extension)
2. Terminal - [iTerm2](https://www.iterm2.com/)
3. Editor - ~[MacVim](https://github.com/macvim-dev/macvim/releases)~ I just install this from homebrew now.
4. Window management - [SizeUp](http://www.irradiatedsoftware.com/sizeup/) ($13 for the non-trial version; I've found this to be more reliable than ShiftIt, though it is free)
5. Clipboard tool - [Flycut](https://itunes.apple.com/us/app/flycut-clipboard-manager/id442160987?mt=12) (Free)
6. Colors for terminal and tools that are easier on the eyes - [Solarized](http://ethanschoonover.com/solarized)
7. Install dotfiles. Don't have dotfiles? You should! Feel free to [start with mine](https://github.com/jemiahlee/dotfiles) (I end up installing this in both my vagrant shell and my local shell)
8. More powerful git commands with [scm_breeze](https://github.com/ndbroadbent/scm_breeze) (installed with my dotfiles, if you use them)
9. Automatically switching between WiFi and Desk Ethernet: [ControlPlane](http://www.controlplaneapp.com/)
10. Screensavers, if you care about that kind of thing: [xscreensaver](https://www.jwz.org/xscreensaver/download.html)
11. Install homebrew if it's not already installed (You can run "brew list" on the command line to see whether it's already installed):

        # This will also likely attempt to install the Xcode command-line tools.

        /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
  
        # after you've installed it
        brew install wget python node coreutils grep the_silver_searcher git libxml2 gpg enscript gnu-tar python@3
        brew cask install caskroom/cask/java macvim mactex iTerm2

12. Install RVM (Ruby version manager):

        gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
        \curl -sSL https://get.rvm.io | bash -s stable
        rvm install ruby-2.3

13. Go to System Settings -> Users & Groups -> <your user> -> Login Items and make sure that
    1. iTunes isn't getting started
    2. Flycut starts at login
    3. SizeUp starts at login