Adding a New Config to Stow

# 1. Create the stow package directory structure

```bash
mkdir -p ~/.dotfiles/PACKAGE_NAME/.config
```

# 2. Move your actual config into the stow package

```bash
mv ~/.config/PACKAGE_NAME ~/.dotfiles/PACKAGE_NAME/.config/
```

# 3. Let Stow create the symlink

```bash
stow -d ~/.dotfiles -t ~ -v PACKAGE_NAME
```

# 4. Verify the symlink was created

```bash
ls -la ~/.config/PACKAGE_NAME
```

# Stow a package (create symlinks)

```bash
stow -d ~/.dotfiles -t ~ PACKAGE_NAME
```

# Unstow a package (remove symlinks)

```bash
stow -D -d ~/.dotfiles -t ~ PACKAGE_NAME
```

# Restow (unstow + stow - useful for updates)

```bash
stow -R -d ~/.dotfiles -t ~ PACKAGE_NAME
```

# Stow all packages in .dotfiles

```bash
stow -d ~/.dotfiles -t ~ \*/
```

# Verbose output (shows what's being linked)

```bash
stow -v -d ~/.dotfiles -t ~ PACKAGE_NAME
```

# Dry run (see what would happen without making changes)

```bash
stow --dry-run -v -d ~/.dotfiles -t ~ PACKAGE_NAME Git Workflow for Dotfiles
```

# After making changes to a stowed config:

```bash
cd ~/.dotfiles
```

# Stage the changes

```bash
git add PACKAGE_NAME/
```

# Commit with descriptive message

```bash
git commit -m "Update PACKAGE_NAME config"
```

# Push to remote (if you have one)

```bash
git push
```

# On a NEW machine, clone and stow:

```bash
git clone https://github.com/YOUR_USERNAME/dotfiles.git ~/.dotfiles cd ~/.dotfiles stow -d ~/.dotfiles -t ~ \*/ Useful Tips
```

# Check which packages are currently stowed

```bash
ls ~/.dotfiles/
```

# Verify a symlink points to the right place

```bash
readlink -f ~/.config/PACKAGE_NAME
```

# Test if config is accessible

```bash
test -f ~/.config/PACKAGE_NAME/init.lua && echo "OK"
```

# Remove stowed config temporarily (keeps files in .dotfiles)

```bash
stow -D -d ~/.dotfiles -t ~ PACKAGE_NAME
```

# Update all stowed packages

```
.dotfiles/
├── nvim/
│   └── .config/
│       └── nvim/
│           ├── init.lua
│           ├── lazy-lock.json
│           └── lua/
│               └── plugins/
├── kitty/
│   └── .config/
│       └── kitty/
│           └── kitty.conf
└── shell/
    └── .bashrc
```

# If symlink already exists and stow fails:

```bash
rm ~/.config/PACKAGE_NAME stow -d ~/.dotfiles -t ~ PACKAGE_NAME
```

# If you get "existing target" error:

```bash
stow -D -d ~/.dotfiles -t ~ PACKAGE_NAME # Unstow first stow -d ~/.dotfiles -t ~ PACKAGE_NAME # Then restow
```

# Check for conflicts:

```bash
stow --test -v -d ~/.dotfiles -t ~ PACKAGE_NAME 
```

# Add new config:

```bash
stow -d ~/.dotfiles -t ~ NEW_PACKAGE
```

# Update existing config:

```bash
stow -R -d ~/.dotfiles -t ~ PACKAGE_NAME
```

# Remove from stow:

```bash
stow -D -d ~/.dotfiles -t ~ PACKAGE_NAME
```

# List all packages:

```bash
ls ~/.dotfiles/
```
