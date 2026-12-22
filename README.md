# dotfiles

## Installation & Initialization

To install chezmoi and initialize the configs run:

```bash
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply --ssh stephanrenggli
```

During initialization, chezmoi prompts for your Git name and email. These are
stored in your machine-local chezmoi config and used on the first apply.

For unattended initialization, supply both prompt values explicitly:

```bash
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply --ssh \
  --promptString 'Git name=Your Name,Git email=you@example.com' stephanrenggli
```

## Updating your Git identity

Edit `~/.config/chezmoi/chezmoi.toml`, replacing any old placeholder values
with your actual Git name and email:

```toml
[data]
    name = "Your Name"
    email = "you@example.com"
```

Then apply the changes and verify the identity:

```bash
chezmoi apply
git config --global user.name
git config --global user.email
```

Existing values are reused during initialization, including old placeholders;
they are not automatically replaced by the new prompts. Repository-specific Git
configuration can override the global identity.
