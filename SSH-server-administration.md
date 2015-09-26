# SSH server administration

## Preamble
For security reason and easier administration, access to `debris` SSH server is allowed only by public-key method.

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
This step only authenticate the client, but it is not sufficient. At this moment, the client will be dropped because no rights are linked to the client.    
`debut` is needed for administration, but connection is done via usual Erlang node connection (same cookie). A good practice is to simply add a `debut` tool in `debris` home directory, sharing same secret cookie. User administration cannot be done remotely via SSH, but anyway, the administrator have to connect to `debris` environment in order to add a public key (see above), giving rights to a new comer can be done at same time.   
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
