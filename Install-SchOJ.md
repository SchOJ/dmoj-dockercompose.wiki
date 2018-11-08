0. Install Docker.
1. Clone (or [download the zip](https://github.com/SchOJ/dmoj-dockercompose/archive/master.zip) of) this repository.
2. If you are cloning, run `git submodule init` and `git submodule update`.
3. If you are downloading the zip, download [dmoj-judge](https://github.com/SchOJ/dmoj-judge/archive/master.zip) and [dmoj-site](https://github.com/SchOJ/dmoj-site/archive/master.zip), then extract them to `build/judge` and `build/site`. Make sure there is one `Dockerfile` each in `build/site/Dockerfile` and `build/judge/Dockerfile`.
4. Change the configurations of dmoj-judge ([tutorial](https://github.com/SchOJ/dmoj-dockercompose/wiki/Configure-dmoj-judge)) and dmoj-site ([tutorial](https://github.com/SchOJ/dmoj-dockercompose/wiki/Configure-dmoj-site), only the part of `Dockerfile` and `local_settings.py`).
5. Run `docker-compose build`.
6. Run `docker-compose up -d`.
7. Check everything is working fine.
8. Modify the site settings ([tutorial](https://github.com/SchOJ/dmoj-dockercompose/wiki/Configure-dmoj-site), the part of "After the server is running").
9. Add your questions, datas and enjoy.