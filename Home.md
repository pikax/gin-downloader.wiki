Welcome to the gin-downloader wiki!

TODO improve wiki


# gin-downloader
gin-downloader uses some libraries:
* [requestretry](https://github.com/FGRibreau/node-request-retry) to make request on most of the websites (aka without cloudflare), that means if the website returns a network error, the same page will be requested again.
* [promise-queue](https://github.com/promise-queue/promise-queue) to queue request, if we spam the website with a bunch of request, most likely it will ratelimit us.



# MangaHere
Mangahere as a ratelimit, if we request more than 6 pages concurrently it will take a long time because of the ratelimit.




