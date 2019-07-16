## Notes

- NetKAN is checked out for pull request generation and web hook identifier lookup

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
sudo apt-get install python3-distutils postgresql nodejs python-pip virtualenv redis-tools npm
```

## Naming

| Server | External host | Branch | Description |
| --- | --- | --- | --- |
| sd1.52k | [spacedock.info](https://spacedock.info) | master | Current production server |
| sd2.52k | [beta.spacedock.info](https://beta.spacedock.info) | beta | Stable-ish changes to be merged into production |
| sd6.52k | [alpha.spacedock.info](https://alpha.spacedock.info) | alpha | Latest raw changes merged from fix/feature branches |

## Server clean-up

- [x] Get systemd working (`start.sh` works, `systemctl start spacedock.target` maxes out CPU and RAM)

- [x] Fix redirect() calls to not hard code spacedock.info

  ~~config.ini dev.domain property?~~

  ~~Learn about flask redirect~~

  ~~Reverse proxy config missing? https://httpd.apache.org/docs/2.4/mod/mod_proxy.html#proxypassreverse~~

  ~~How does it work in ATS? https://docs.trafficserver.apache.org/en/7.1.x/index.html~~

  https://docs.trafficserver.apache.org/en/7.1.x/admin-guide/files/records.config.en.html#proxy-config-url-remap-pristine-host-hdr

  > btw reson i hard coded the domain in places is that the code insists on adding the local hostname (sd1.52k) in front and not the external domain (spacedock.info)
  > if you can find a solution to that i will be very happy :)
  > It needs some cleaning before we can merge it (has hardcoded spacedock.info for redirects).

- [x] Merge back prod changes to GitHub

  ~~What to do with dev branch? - Obsolete, deprecate~~

- [ ] Set up hooks so code gets auto updated with commits/merges on GitHub

  <details><summary>Details...</summary>

  ![hook screenshot](https://i.imgur.com/JWCtCmP.png)

  </details>

  ~~The pull command uses the wrong branch~~

  ~~Need to get systemd working first because that's how it restarts~~

  ~~Need to install git~~

  config.ini properties:
    - `dev.hook_ips`
    - `dev.hook_repository`
    - `dev.hook_branch` - change this to a dev branch?
    - `dev.restart_command`

- [x] alpha and beta server go-lives

  ~~Make branches~~

  > only run one iunstance of gunicorn because its only for testing not for many people hammering it

  > The goal is to create installations and ways for everyone willing help with development and for me to know when a codebase its stable enough to deploy.
  > ﻿ the config.ini in that folder contains db credentials for testing and stageing but you need to create tables.

- [x] Fix config.ini dev.source-code property (still says KerbalStuff)

## Future enhancements

- [ ] `created` property for mod_version in API
- [ ] Refactor CKAN notifications into game-neutral plugins
- [ ] Allow changing name (LGG says you can't)
- [ ] Allow request removal from CKAN

### Web hooks

- [ ] SpaceDock-Notify should be handled by CKAN
- [ ] Pull request generation should be handled by CKAN
