# git

### connecting with ssh key
[generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

#### keys can be found at folder 
C:\Users\sudee\.ssh

#### start ssh-agent
```
PS C:\WINDOWS\system32> Get-Service -Name ssh-agent | Set-Service -StartupType Manual
PS C:\WINDOWS\system32> Start-Service ssh-agent
```

#### add keys to ssh-agent
```
PS C:\WINDOWS\system32> ssh-add c:/Users/sudee/.ssh/id_ed25519_sgevm
Identity added: c:/Users/sudee/.ssh/id_ed25519_sgevm (sudeep.ghag.ext@gmail.com)
```
#### add public key to GitHub online account
https://github.com/settings/keys

