## How It Looks

<img width="1440" height="900" alt="GnuPG terminal preview" title="GnuPG terminal preview" src="https://raw.githubusercontent.com/wiki/ivmg5/dotfiles/images/gpg.png" />

## Official Repository

[https://gnupg.org](https://gnupg.org)

## Requirements

The Brewfile installs `gnupg` and `pinentry-mac`.

## Why I Use It

GPG lets me sign Git commits and tags so their origin can be verified. Pinentry Mac gives passphrase prompts a native interface instead of depending on the current terminal state.

## Setup

Copy `.gnupg/gpg-agent.conf`; it contains only the pinentry program path. Then protect the directory and create a key locally:

```zsh
chmod 700 "$HOME/.gnupg"
find "$HOME/.gnupg" -type f -exec chmod 600 {} +
gpg-connect-agent reloadagent /bye
gpg --full-generate-key
gpg --list-secret-keys --keyid-format=long
```

Configure Git with your own key ID in the untracked local file included by `.gitconfig`:

```zsh
git config --file "$HOME/.gitconfig.local" user.signingkey <KEY_ID>
git config --file "$HOME/.gitconfig.local" commit.gpgsign true
git config --file "$HOME/.gitconfig.local" tag.gpgsign true
gpg --armor --export <KEY_ID> > public-key.asc
```

Upload only the armored public key to GitHub. Never commit the contents of `~/.gnupg`, private keys, revocation certificates, or exported secret keys.

## Usage

```zsh
git commit -S -m "message"
git tag -s <tag> -m "message"
git log --show-signature -1
gpg --verify <signature> <file>
```
