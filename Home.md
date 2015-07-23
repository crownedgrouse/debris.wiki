Welcome to the debris wiki!

# what is debris ?

`debris` is an Erlang/OTP application to manage, serve and even mirror Debian packages repositories.

`debris` is http server agnostic, thanks to the excellent `simple_bridge` project. Non Erlang http servers can even be used, like Apache, Nginx, by not starting the debris' http layer and let your external http server serve the static pages.
