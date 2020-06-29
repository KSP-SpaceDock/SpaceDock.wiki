## Notes

Required Apache2 modules:

- expires
- rewrite
- proxy
- xsendfile
- proxy_http
- proxy_balancer
- lbmethod_byrequests

```
sudo apt-get install libapache2-mod-xsendfile
sudo a2enmod expires
sudo a2enmod rewrite
sudo a2enmod proxy
sudo a2enmod xsendfile 
sudo a2enmod proxy_http
sudo a2enmod proxy_balancer 
sudo a2enmod lbmethod_byrequests
```

Other dependencies:

```
sudo apt-get install python3-distutils python3-dev postgresql nodejs python-pip virtualenv redis-tools npm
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
