# Ignore Files Globally

```bash
git config --global core.excludesfile '~/.gitignore_global'
```

## Example `.gitignore_global`

```bash
# Vim buffers.
*.swp
*.swo
```

# Project Specific Email Addresses 

## Create the Global Alias:
```bash
      $ git config --global alias.workprofile 'config user.email "user@work-email.com"'
```

## Use the Alias in Appropriate Projects: 
```bash
      $ cd path/to/work/project/
      $ git workprofile 
```
