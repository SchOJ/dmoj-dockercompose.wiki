* [schoj/judge](https://hub.docker.com/r/schoj/judge/)

    Judge server for DMOJ.

* [schoj/site](https://hub.docker.com/r/schoj/site/)

    Main site as well as database server for DMOJ.

They are prebuilt on Docker Hub. However, the version of Docker Hub are build without any configuration. You need to configure it by yourself.

---

To use them together, see [Install SchOJ](https://github.com/SchOJ/dmoj-dockercompose/wiki/Install-SchOJ).

It's also possible to use them seperately. For site there are no extra configurations. For judge, you need to modify the [Dockerfile](https://github.com/SchOJ/dmoj-judge/blob/master/Dockerfile) at the last line, changing `site` to the address or IP of your site.

And for both images, don't forget to **expose the ports** mentioned in their Dockerfiles.