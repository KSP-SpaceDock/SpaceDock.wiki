## Dependencies

```
sudo apt install python3 python3-dev python3-pip python3-virtualenv nodejs npm
sudo apt install postgresql-client redis apache2 libapache2-mod-xsendfile git
```
To enable the required Apache2 modules:
```
sudo a2enmod expires rewrite proxy xsendfileproxy_http proxy_balancer lbmethod_byrequests
```

## Naming

| Server | External host | Branch | Description |
| ------ | ------------- | ------ | ----------- |
| sd1.52k | [spacedock.info](https://spacedock.info) | master | Current production server |
| sd2.52k | [beta.spacedock.info](https://beta.spacedock.info) | beta | Stable-ish changes to be merged into production |
| sd6.52k | [alpha.spacedock.info](https://alpha.spacedock.info) | alpha | Latest raw changes merged from fix/feature branches |


## Future enhancements

- [ ] Refactor CKAN notifications into game-neutral plugins
- [ ] Allow changing name (LGG says you can't)
- [ ] Allow request removal from CKAN
