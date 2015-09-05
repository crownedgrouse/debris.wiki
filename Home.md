![Debris' logo](https://raw.githubusercontent.com/crownedgrouse/debris/master/priv/images/debris_logo_small.jpg)# Welcome to the debris wiki!

# What is `debris` ?

`debris` is an Erlang/OTP application to manage and serve Debian packages repositories.

`debris` is http server agnostic, thanks to the excellent `simple_bridge` project.     
Non Erlang http servers can even be used, like Apache, Nginx, by not starting the debris' http layer and let your external http server serve the static pages.

The goal of this application is to make Debian packages management as trivial as possible, even for newbies, but also professional.

# What `debris` provides ?

* API to add, remove, modify Debian packages integration in repository
* Automatic repository files creation
* GPG signature (use external commands)
* Http server serving files
* Automatic index.html describing repository, using Erlydtl templates, that can be overridden by your own
* Multiple repositories management, mainly for your private .deb packages
* Special behaviour for repositories called "debian" and "ubuntu". See [Official repositories](https://github.com/crownedgrouse/debris/wiki/Official-repositories)
