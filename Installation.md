# Installation

## Install Xcode CLI tools

`xcode-select --install`

## yadm

```sh
  sudo mkdir -p -m 775 /usr/local/bin && \
  sudo chown $USER:staff /usr/local/bin && \
  curl -fLo /usr/local/bin/yadm https://github.com/TheLocehiliosan/yadm/raw/master/yadm && \
  chmod a+x /usr/local/bin/yadm
```

```sh
  yadm clone https://github.com/decayofmind/dotfiles.git
```
