0. Install Docker and docker-compose.
1. Clone (or [download the zip](https://github.com/SchOJ/dmoj-dockercompose/archive/master.zip) of) this repository.
2. If you are cloning, run:

``` sh
git pull --recurse-submodules
git submodule init
git submodule update --remote --recursive
```

3. If you are downloading the zip, download [dmoj-judge](https://github.com/SchOJ/dmoj-judge/archive/master.zip) and [dmoj-site](https://github.com/SchOJ/dmoj-site/archive/master.zip), then extract them to `build/judge` and `build/site`. Make sure there is one `Dockerfile` each in `build/site/Dockerfile` and `build/judge/Dockerfile`.
4. Decide what branch you want to use:

    For `judge`, we support several basic languages. If you want some more languages, run `git checkout multilang` at `build/judge`. Notice that the `multilang` branch may be not up to date. Also, remove the language packages you do not want to use, or the image would be huge (about 7GB)! [Details](https://github.com/SchOJ/dmoj-judge/blob/multilang/Dockerfile)

5. Change the configurations of dmoj-judge ([tutorial](https://github.com/SchOJ/dmoj-dockercompose/wiki/Configure-dmoj-judge)) and dmoj-site ([tutorial](https://github.com/SchOJ/dmoj-dockercompose/wiki/Configure-dmoj-site), only the part of `Dockerfile` and `local_settings.py`).
6. Run `docker-compose build`.
7. Run `docker-compose up -d`.
8. Check everything is working fine.

    The first time run will initialize and migrate the database. You can stop the servers with `Ctrl-C` when the site is ready, for example, if:
    * You can see the site page with the browser (like visiting http://127.0.0.1/)
    * You see `WSGI app 0 (mountpoint='') ready in ...` in the log.
    * You see `Authentication as "key" failed on: [site]:9999` in the log (This failure is normal. We need to configure the key on the site before the judge can connect to the site.)

9. Modify the site settings ([tutorial](https://github.com/SchOJ/dmoj-dockercompose/wiki/Configure-dmoj-site), the part of "After the server is running").
10. Add your questions, add your data and enjoy.