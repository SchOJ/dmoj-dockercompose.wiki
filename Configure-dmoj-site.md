More complicated that `dmoj-judge` (but not so much).

`(optional)` means that is optional **even if** the `if` agrees with what you expect.

## File `Dockerfile`
1. If you want a brand-new site, comment `python manage.py loaddata demo && \` (at about line 45)
2. (optional) If you don't need TLS/SSL, comment `EXPOSE 443` (at about line 64)
3. (optional) If you need to connect to extra judge servers (besides the one configured in `docker-compose.yml`), uncomment `#EXPOSE 9998` and `#EXPOSE 9999` (at last two lines)

## File `local_settings.py`
1. Change `SECRET_KEY` to a random value (you can use [this](http://www.miniwebtool.com/django-secret-key-generator/) to generate one for you)
2. Fill in one part of `Email configuration` area.
3. Fill in `ADMINS`.
4. Fill in `SERVER_EMAIL`.
5. Fill in `SITE_NAME`, `SITE_LONG_NAME`, `SITE_ADMIN_EMAIL` and `TERMS_OF_SERVICE_URL`

## After the server is running

### Changing the password of `admin`
You can login with username `admin` and password `admin` as a superuser.

**Remember** to change the password once you've logged in.

### Creating new administrators
1. Run in your host machine `docker exec -it oj-site /bin/bash` to go into the site container.
2. Run `python manage.py createsuperuser` and create a superuser.
3. Run `supervisorctl restart site` to restart site and fix database automatically.
4. You can login to your site!

### Other things you might be going to do
1. Add judge details (like `id` and `key` you defined in your judge server configuration)
2. At `Flat pages` on the admin panel, add a page of url `/about/`. That will be used when clicking the `ABOUT` button on the navbar.
3. Also change you site address and site name at `Navigation bar > Sites` on the admin panel.

---

To use the schoj/site image seperately, see [Docker images](https://github.com/SchOJ/dmoj-dockercompose/wiki/Docker-images).

---

## FAQ

### How to comment a line on `Dockerfile`?
Add any number of `#` at the beginning of that line.

### How to solve some database errors?
Restarting the site might fix most of them. To restart the site, use `supervisorctl restart site`.