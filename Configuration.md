# Configuration

## Global configuration variables

`name` (type) : _Default value [, Possible values | ...]_    
Description

### Mandatory variables

* `address` (string) : _"0.0.0.0"_   
Bind address.
      
* `port` (integer) : _8000_    
Listen port.
    
* `backend` (atom) : _inets , inets | cowboy | none_   
List of available `simple_bridge` backends.   
`none` disable `simple_bridge` HTTP server start, allowing to serve the repositories as static files by any external http/ftp server.
     
* `document_root` (string) : _"priv/www"_   
HTTP document root.
       
* `repositories` (atom or string list) : _["private"]_    
List of Debian packages repositories.    
**Important** : "debian" and "ubuntu" are special repositories. See [Official repositories](https://github.com/crownedgrouse/debris/wiki/Official-repositories)
     
* `suites` (atom or string list) : _["unstable", "testing", "stable"]_   
List of (main) suites.   
Values must follow release lifecycle, from left to right.   
If older stable repositories are needed to be kept available, usage is to add end to the list "oldstable" "oldoldstable" etc.  
Suite written as atom is considered stand-alone suite and do not belong to normal release lifecycle, for example 'experimental'. Those special suites are not installed automatically by setting : 'NotAutomatic: yes' in Release files.

* `extras` (atom or string list) : _[]_    
List of extras suites linked to each main suites except first one, generally "unstable" suite.    
For example :  ["updates"] will also create "testing-updates" and "stable-updates".   
Those suites are following automatically release lifecycle of main suites (packages in "stable-updates" are moving in "oldstable-updates" on rotation, etc.).   
Extra suites written as atom propagate to main suite that packages should not be installed automatically, for example 'backports' .    
Tip : if `extras` need to apply anyway to first suite, simply add a fake empty '' in head of `suites`.

* `excludes` (string list) : _[]_    
List of final suites to exclude after combination of main suites and extras suffixes.   
Example : ["experimental-updates", "experimental-backports"]
         
* `components` (string list) : _["main"]_   
List of components ("contrib" as another example)

* `ssh` (boolean) : false, true | false    
Start (true) or stop (false) the ssh access to `debut` clients. If set to true, shell becomes automatically restricted, even for relx console.

* `ssh_port` (integer) : 2222    
Listen port for ssh server.

* `ssh_system_dir` (string) : "$HOME/.debris/etc/ssh" or "/etc/ssh" or "{debris priv dir}/etc/ssh"       
Directory of ssh system. Private keys must be copied or created here.
By default under "/etc/ssh" (imply being root !) if $HOME = "/root", or "$HOME/.debris/etc/ssh" if $HOME is set, otherwise in "etc/ssh" under `debris`' private directory.

* `admin_passwd` (string) : ""    
Admin password for user rights administration. Administration will be unavailable if left empty. Password will be crypted injectively with SHA256 at application start (first application operation) and config key replaced in node memory, so that real password cannot be stolen at runtime. Administration in `debut` utility will ask for a password and this password will be crypted injectively with SHA256 by `debris` and compared to its admin password. 

### Optional variables

* `fqdn` (string) : _{Hostname}:{port}_  
Fully qualified domain name to be displayed in index.html.   
Needed if `debris` must be exposed to Internet and is running behind a proxy or is NATed by a firewall.   
Example :  http://**deb.mydomain.org**/debian while `debris` running in fact in DMZ/LAN on http://**my.localdomain.priv:8000**/debian .
* `gpg_binary` (string) :   
Path to your gpg binary. For security reason, path must be absolute.   
Mandatory if gpg signature needed.
* `gpg_user` (string) :    
 A valid gpg user or key identifier.
* `gpg_passphrase_file` (string) :    
Path to the file containing passphrase for your gpg key. This file must be readable for user running the debris' Erlang node.
MUST not be under `document_root` or `debris` won't start, for obvious security reason.
* `mode` (atom) : _d , d | u_   
Debian (_d_) and Ubuntu (_u_) repositories are slightly different, mainly in Codename use.   
By setting this variable you can choose between both mode. 
* `index` (boolean) : true, true | false    
Should `debris` create the index.html files, or not, for all repositories. Default to yes (true).   


### _"If you know what you are doing"_ variables

* `origin` (string) :    
Origin in Release file(s) for suite(s).     
An usual automatic origin is forged otherwise.
* `label` (string) :    
Label in Release file(s) for suite(s).     
An usual automatic label is forged otherwise.
* `description` (string) :    
Description in Release file(s) for suite(s).     
Mainly for private .deb repositories .   
An usual automatic description is forged otherwise.
* `priv_dir` (string | 'legacy') : _~/.debris/_   
Directory where application data is stored. If atom 'legacy' is set, use the application `code:priv_dir/1`, but result in data dispersion in releases directories. Note that in all cases, a subdirectory named with current application version will be used under this base directory.
Use it only for good reasons !

## Override-able configuration variables

Some variables can be overridden if necessary per repository, otherwise global variable apply.

* `suites`
* `components`
* `fqdn`
* `gpg_binary`
* `gpg_user`
* `gpg_passphrase_file`
* `origin`
* `label`
* `description`
* `mode`

### Example
```
[ % Configuration example  
{debris,    
         [ {address, "0.0.0.0"}    
          ,{backend, inets}   
          ,{document_root, "/var/www/"}     
          ,{port, 8888}    
          ,{fqdn, "my.domain.org" } % Public server name exposed   
          ,{repositories, ["private", "corporate"]}
          % Override default values for "corporate"   
          ,{corporate, [ % Key must be an atom even if repository written as string
                          {suites, ["unstable", "testing", "stable", "oldstable"]}  
                         ,{components, ["main", "contrib"]}   
                    ] }   
         ]}   
]. 
``` 


 