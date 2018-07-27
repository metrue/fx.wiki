* MacOS

```
brew tap metrue/homebrew-fx
brew install fx
```

* Linux/Unix

To install fx, you can use the [install script](https://github.com/metrue/fx/blob/master/scripts/install.sh) using cURL:

```
curl -o- https://raw.githubusercontent.com/metrue/fx/master/scripts/install.sh | bash
```

or Wget:

```
wget -qO- https://raw.githubusercontent.com/metrue/fx/master/scripts/install.sh | bash
```

fx will be installed into /usr/local/bin, if fx not found after installation, you may need to checkout if `/usr/local/bin/fx` exists.
sometimes you may need `source ~/.zshrc` or `source ~/.bashrc` to make fx available on `$PAHT`.

* Window

You can go the release page to [download](https://github.com/metrue/fx/releases) fx manually;