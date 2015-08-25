# Configuration

## Global configuration variables

`name` (type) : _Default value [, Possible values | ...]_    
Description

### Mandatory variables

* `address` (string) : _"0.0.0.0"_   
Bind address.
* `port` (integer) : _8000_    
Listen port.
* `backend` (atom) : _inets , inets | cowboy_   
List of available `simple_bridge` backends.
* `document_root` (string) : _"priv/www"_   
HTTP document root.
* `repositories` (atom or string list) : _["debian"]_    
List of Debian packages repositories.
* `suites` (string list) : _["unstable", "testing", "stable"]_   
List of suites.   
Values must follow release lifecycle, from left to right.   
If older stable repositories is needed to be kept available, usage is to add end to the list "oldstable" "oldoldstable" etc.
* `components` (string list) : _["main"]_   
List of components ("contrib" as another example)

### Optional variables

* `fqdn` (string) : _{Hostname}:{port}_  
Fully qualified domain name to be displayed in index.html.   
Needed if `debris` must be exposed to Internet and is running behind a proxy or is NATed by a firewall.   
Example :  http://**deb.mydomain.org**/debian while `debris` running in fact on http://**my.localdomain.priv:8000**/debian .

## Override-able configuration variables

Some variables can be overridden if necessary per repository, otherwise global variable apply.

* suites
* components

 