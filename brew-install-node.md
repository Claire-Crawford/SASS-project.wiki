==> Summary
🍺  /usr/local/Cellar/icu4c/67.1: 258 files, 71.2MB
==> Installing node
==> Pouring node-14.7.0.catalina.bottle.tar.gz
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> Summary
🍺  /usr/local/Cellar/node/14.7.0: 4,670 files, 61.8MB
==> `brew cleanup` has not been run in 30 days, running now...
Removing: /Users/sherriecrawford/Library/Caches/Homebrew/gettext--0.20.2_1.catalina.bottle.tar.gz... (8.4MB)
Removing: /Users/sherriecrawford/Library/Caches/Homebrew/git--2.26.2_1.catalina.bottle.tar.gz... (18.3MB)
Removing: /Users/sherriecrawford/Library/Logs/Homebrew/gettext... (64B)
Removing: /Users/sherriecrawford/Library/Logs/Homebrew/pcre2... (64B)
Removing: /Users/sherriecrawford/Library/Logs/Homebrew/git... (64B)
==> Caveats
==> icu4c
icu4c is keg-only, which means it was not symlinked into /usr/local,
because macOS provides libicucore.dylib (but nothing else).

If you need to have icu4c first in your PATH run:
  echo 'export PATH="/usr/local/opt/icu4c/bin:$PATH"' >> ~/.zshrc
  echo 'export PATH="/usr/local/opt/icu4c/sbin:$PATH"' >> ~/.zshrc

For compilers to find icu4c you may need to set:
  export LDFLAGS="-L/usr/local/opt/icu4c/lib"
  export CPPFLAGS="-I/usr/local/opt/icu4c/include"