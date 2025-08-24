# SSH

## Generate and use SSH keys

1. Generate an ssh key

```bash
ssh-keygen -t ed25519 -C "<optional-comment>"
```

2. Copy the ssh key to the machine you want to use it on

```bash
ssh-copy-id -i /chosen/path/file.pub hostname@192.168.100.69
```

3. Log in using the ssh key

```
ssh -i /chose/path/file hostname@192.168.100.69
```

Sources and additional information:

- [Generating a new SSH key and adding it to the ssh-agent - Github Docs](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- [How to Use ssh-keygen to Generate a New SSH Key? - SSH Academy](https://www.ssh.com/academy/ssh/keygen)
- [How to generate and use SSH keys for secure authentication on Linux, macOS, and Windows - Janne Ruostemaa (UpCloud)](https://upcloud.com/docs/guides/use-ssh-keys-authentication/)

## Creating ssh aliases

1. Create/open the `~/.ssh/config` file.

2. Add an entry

```conf
# basic config
Host webserver
    HostName 192.168.100.69
    User Matt

# alias with a ssh key logging
# and a custom port
Host supermega
    HostName 192.168.100.69
    User Ryan
    Port 80085
    IdentityFile ~/chose/path/key
```

Sources and additional information:

- [How To Create SSH Alias In Linux - Sk (OSTechnix)](https://ostechnix.com/how-to-create-ssh-alias-in-linux/)

# Markdown

## Converting markdown to PDF

```bash
nix-shell --pure -p pandoc librsvg -p texlive.combined.scheme-full \
--run "pandoc INPUTFILE.md -o OUTPUTFILE.pdf -V 'fontfamily:dejavu' \
-V colorlinks=true -V geometry:margin=1in"
```

## edit history with git

### Remove a file from a recent history

```
# example: fix last 3 commits
git rebase -i HEAD~3
# change the commits that touched .env from 'pick' to 'edit' (or 'e')
# for each stop:
git rm --cached --ignore-unmatch .env
git commit --amend --no-edit
git rebase --continue

git push --force-with-lease
```