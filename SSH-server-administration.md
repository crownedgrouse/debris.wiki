# SSH server administration

## Preamble
`debris`' SSH server is started only if `{ssh, true}` is set in configuration.    
Be sure also that listen port is free, default is 2222.
For security reason and easier administration, access to `debris` SSH server is allowed only by public-key method.    
If ssh is enabled, shell becomes automatically restricted, even for relx console. 

## Creating system directory
Your `debris` release will probably not running as root, by the way it is not recommended nor needed.    
Thus, access to `/etc/ssh/` directory will not be possible. `debris` needs its own ssh system directory.   
For example, create the directory `~/.debris/etc/ssh/` .    
Jump into it and create the server keys (Do not set any pass-phrase for both key ) :   
```
cd ~/.debris/etc/ssh/
ssh-keygen -t rsa -f ssh_host_rsa_key
ssh-keygen -t dsa -f ssh_host_dsa_key
chmod 600 *

```

## Managing new comers
When wanting to add a new comer, you simply have to add its public key to `~/.ssh/authorized_keys` where `~` is the home of the user running the `debris` release.   
```
cat new_comer.pub >> ~/.ssh/authorized_keys
```
This step only authenticate the client, but it is not sufficient.     
At this moment, the client will be dropped because no rights are linked to the client.    
`debut` is needed for administration, but connection is done via usual Erlang node connection (same cookie than `debris`) and an admin password set in `debris` configuration. A good practice is to simply add a `debut` tool in `debris` home directory.     
This admin password is crypted injectively at start and config key replaced in memory, so that real password cannot be stolen at runtime.    
User administration cannot be done remotely via SSH, mainly for security reason, but anyway, the administrator have to connect to `debris` environment in order to add a public key (see above), giving rights to a new comer can be done at same time.   
Another reason is that administrator can start/stop SSH server, doing this via SSH would result in shooting itself in the foot.    
Giving rights to the new comer is done via `debut` administration command, see Wiki for this. The rights for a same user can be different depending repositories.

## Security considerations
* `debris` not running as root
* Clients are connecting only with public-key method
* Clients are connecting on a restricted Erlang shell
* User management not available via SSH connection 
* Clients actions are logged
* Automatic client banning on unauthorized action (a user do not use `debut` but connect with ssh and try to do something nasty)
* SSH access can be stopped independently 
* Users can be unauthorized by administration command

## Troubleshooting
* "no hostkey alg" : SSH server do not find any key to use. Please check that `ssh_system_dir` is existing, containing `ssh_host_rsa_key` and `ssh_host_dsa_key`, only readable by `debris` release user.
* "Permission denied (publickey)." : Your public key is not known by the SSH server. Check it is added to `~/.ssh/authorized_keys` (server side).
* "Connection to x.x.x.x closed by remote host" : Either your public key is known but your are not allowed to connect or SSH server was stopped (intentionally or not).
