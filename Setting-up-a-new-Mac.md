

1. Browser: https://www.google.com/chrome/browser/desktop/
  - JSON Viewer: https://chrome.google.com/webstore/detail/json-viewer/gbmdgpbipfallnflgajpaliibnhdgobh
  - DHC REST Client: https://chrome.google.com/webstore/detail/dhc-rest-client/aejoelaoggembcahagimdiliamlcdmfm
  - JIRA link maker (clone or fork this, and then import it locally as a dev extension): https://github.com/jemiahlee/jira-link-extension
2. Terminal - [https://www.iterm2.com/](iTerm2)
3. Window management - [http://www.irradiatedsoftware.com/sizeup/](SizeUp) ($13, feel free to buy and expense) (I've found this to be more reliable than ShiftIt, though it is free)
4. Clipboard tool - [https://itunes.apple.com/us/app/flycut-clipboard-manager/id442160987?mt=12](Flycut) (Free)
5. Colors for terminal and tools that are easier on the eyes - [http://ethanschoonover.com/solarized](Solarized)
6. Install dotfiles. Don't have dotfiles? You should! Feel free to start with mine: https://github.com/jemiahlee/dotfiles (I end up installing this in both my vagrant shell and my local shell)
7. Making git awesome: https://github.com/ndbroadbent/scm_breeze (installed with my dotfiles, if you use them)
8. Automatically switching between WiFi and Desk Ethernet: http://www.controlplaneapp.com/
9. Screensavers, if you care about that kind of thing: [https://www.jwz.org/xscreensaver/download.html](xscreensaver)
10. Install homebrew if it's not already installed (You can run "brew list" on the command line to see whether it's already installed):
    ```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
  
# after you've installed it
brew tap homebrew/dupes
brew install wget python node coreutils homebrew/dupes/grep the_silver_searcher gitlibxml2 gpg
# This will also likely attempt to install the Xcode command-line tools.
```

11. Install RVM (Ruby version manager)
    ```
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
$ \curl -sSL https://get.rvm.io | bash -s stable
$ rvm install ruby-2.3
```