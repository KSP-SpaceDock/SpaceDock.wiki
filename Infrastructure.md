## Naming

| Server | External host | Branch | Description |
| ------ | ------------- | ------ | ----------- |
| sd1.52k | [spacedock.info](https://spacedock.info) | master | Current production server |
| sd2.52k | [beta.spacedock.info](https://beta.spacedock.info) | beta | Stable-ish changes to be merged into production |
| sd6.52k | [alpha.spacedock.info](https://alpha.spacedock.info) | alpha | Latest raw changes merged from fix/feature branches |

## web server setup

The backend is a Flask application run with gunicorn.
An Apache Web Server in the same container handles requests to static files (mod zips, background images, JS/CSS/fonts), and proxies dynamic requests to gunicorn.
In front of all web servers of all containers is an Apache Traffic Server, which handles all the caching.

## Future enhancements

- [ ] Refactor CKAN notifications into game-neutral plugins
- [ ] Allow changing name (LGG says you can't)
- [ ] Allow to request removal from CKAN
