# Deployed Environment
Currently, the WoUSO framework is used for the Introduction to Operating Systems class (USO, 1st year) (https://wouso.cs.pub.ro/) and the Operating Systems class (SO, 3rd year) (https://woso.cs.pub.ro/).

The server in use is `wouso.cs.pub.ro`. It uses nginx and MySQL.

## Server Configs

nginx configuration is stored in `/etc/nginx/sites-enabled/`:

    root@wouso:/etc/nginx/sites-enabled# ls -l
    total 0
    lrwxrwxrwx 1 root root 33 Jan 22  2013 woso.cs.pub.ro -> ../sites-available/woso.cs.pub.ro
    lrwxrwxrwx 1 root root 40 Dec  8 11:58 wouso-next.rosedu.org -> ../sites-available/wouso-next.rosedu.org
    lrwxrwxrwx 1 root root 34 Jan 31  2012 wouso.cs.pub.ro -> ../sites-available/wouso.cs.pub.ro

The above files store configurations for:

* [World of SO](https://woso.cs.pub.ro): in `woso.cs.pub.ro`
* [World of USO](https://wouso.cs.pub.ro): in `wouso.cs.pub.ro`
* [World of USO Next](https://wouso-next.rosedu.org): in `wouso-next.rosedu.org`

The configuration files store both HTTP and HTTPS-based information.

`wouso-next.rosedu.org` is the up-to-date running instance of `wouso` and may be used for development purposes and live testing of the latest features before pushing them to `wouso.cs.pub.ro`.

`wouso.cs.pub.ro` uses a separate URL for each year/version of the game:

* [WoUSO 2011](https://wouso.cs.pub.ro/2011/)
* [WoUSO 2012](https://wouso.cs.pub.ro/2012/)
* [WoUSO 2013](https://wouso.cs.pub.ro/2013/)

## WoUSO Framework Content

The user `wouso` from `wouso.cs.pub.ro` stores most of the content used for the games.