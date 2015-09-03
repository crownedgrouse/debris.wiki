# Official repositories

`debris` was mainly created to manage and serve private .deb packages.   
For example : 
* Deploy private packages inside a company LAN
* Software editor allowing customers to download packages
* Open-source editor

In order not to interfere with official debian family releases, "debian" and "ubuntu" values in `repositories` configuration variable are treated differently. This is why default value is "private".

Using "debian" or "ubuntu" will ask `debris` to simply serve the files and won't do any package management. A mirror of official repositories is expected to be there.

`debris` do not clone official repositories itself, it's up to you to do it by the mean you prefers, and probably with Debian maintainers team agreement for an official mirror.

Idea behind this is to discourage people to name their own repositories "debian" or "ubuntu" to avoid confusion, while allowing to have private official release mirror, inside a company LAN for example.

Note : Official mirrors and private repositories (i.e not called "debian" or "ubuntu") can be managed by `debris` at same time.

However, if you are Debian maintainer and wanting to evaluate `debris` (who knows !?...), or if you really know what you are doing, compile the project with `-DOFFICIAL` in order to remove this constraint.
