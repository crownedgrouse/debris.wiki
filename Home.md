Welcome to the debris wiki!

# What is `debris` ?

`debris` is an Erlang/OTP application to manage, serve and even mirror Debian packages repositories.

`debris` is http server agnostic, thanks to the excellent `simple_bridge` project.     
Non Erlang http servers can even be used, like Apache, Nginx, by not starting the debris' http layer and let your external http server serve the static pages.

The goal of this application is to make Debian packages management as trivial as possible, even for newbies, but also professional.

# What `debris` provide ?

* API to add, remove, modify Debian packages integration in repository
* Automatic repository files creation
* GPG signature (use external commands)
* Http server serving files
* Automatic index.html describing repository, using Erlydtl templates, that can be overridden by your own
* Multiple repositories management, for example debian, ubuntu, or for your private .deb packages
