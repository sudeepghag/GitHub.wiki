# Setup

***

#### connecting with ssh key
[generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

> Generate SSH keys

> Open Git Bash.
```
ssh-keygen -t ed25519 -C "your_email@example.com"
ssh-add c:/Users/YOU/.ssh/id_ed25519
```

> keys can be found at folder 
```
C:\Users\YOU\.ssh
```
> add keys to ssh-agent
```
ssh-add c:/Users/sudee/.ssh/id_ed25519_sgevm
Identity added: c:/Users/sudee/.ssh/id_ed25519_sgevm (*******@gmail.com)
```
> add public key to GitHub online account
https://github.com/settings/keys

> Error
```
git clone -v --progress git@github.com:sgevm/hello-world.git
Cloning into 'hello-world'...
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```
> Solution

> The solution is to edit or create ~/.ssh/config to contain the following:
```
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/{{github-key}}
```