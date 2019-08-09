First of all, thanks for considering contributing to SpaceDock!

## About the SpaceDock development process
### Branching system

Spacedock uses the following branching system for development:
* **`alpha`**: This is where development happens. All changes (features/enhancements and bug fixes) go here first. If you want to do code changes, you should branch off of the `alpha` branch.  
You can access a server running this code at https://alpha.spacedock.info/
* **`beta`**: Once a change has been cooked long enough, and it is confirmed that it works as intended without unwanted side effects, it will be merged into the `beta` branch, together with potential bug fixes for it that have been merged to alpha before too. Now to confirm it is _really_ doing what it should do.  
You can access a server running this code at https://beta.spacedock.info/
* **`master`**: this branch always matches production, i.e. that's the code that runs https://spacedock.info/. For that reason, everything that gets merged there should be rock stable!

---

Current problems and enhancement requests are tracked in the [GitHub Issues](https://github.com/KSP-SpaceDock/SpaceDock/issues) section. If you need something to work on, go through this list.

The team is communicating via a Matrix/Riot server. You can access it at https://im.52k.de/. It is also bridged to a Discord server (https://discord.gg/fMkwgKS) and IRC channel (https://webchat.esper.net/#spacedock).  
That means, if somebody writes a message on one communication platform, you can also read it on the two others.


## Develop for SpaceDock
### Clone the repository from GitHub
```sh
cd ~
mkdir git-reps
cd git-reps
git clone https://github.com/KSP-SpaceDock/SpaceDock.git
cd SpaceDock
```

However, you might want to [fork it](https://help.github.com/en/articles/fork-a-repo) first.


### Setting up the development environment
#### Using Docker
The easiest way to set up the dev environment is using [Docker](https://docs.docker.com/install/). Docker is a containerization tool, that allows you to run a local instance of SpaceDock without needing to install and fiddle around with webservers, databases, networking, dependencies and all the other complicated stuff.  
It's available for Windows 10 Pro, macOS and Linux distributions, take a look at the System Requirements on their installation page.

You also need [Docker Compose](https://docs.docker.com/compose/install/) to be installed.

If you need help setting up Docker, contact the SpaceDock team. We will try our best to get you started. Also your preferred search engine has a lot of answers on that topic.

#### Manual Setup
[TODO] By someone who knows how to do that and what to be aware of.

### Starting the server
If you did the code changes you want to try out, you can start a local server with `./start-server.sh` if you are using Docker.  
This will start the Docker daemon if it's not running yet, copy some files if they don't exist from previous runs, and start one Docker container after another.

To be specific, it starts the following containers:
* `spacedock_db_1`
* `spacedock_adminer_1`
* `spacedock_redis_1`
* `spacedock_backend_1`
* `spacedock_celery_1`
* `spacedock_frontend_1`.

Once there's a lot of green text saying `done`, go ahead and check out `localhost:5080`. You should see a familiar looking website.  
You can also access the database via an [Adminer](https://www.adminer.org/) interface on `localhost:8080`.

Uploaded mods will be saved under `./storage` in your SpaceDock directory, and the database can be found under `./spacedock-db`. Both folders are mounted to the respective containers, so the data contained in them is consistend and you have something to play around.

---

Postgres, SpaceDocks DBMS, wants to `chown` and `chmod` the `./spacedock-db/pgdata` folder. It must be able to do that, else the startup will fail. So make sure your local git clone is not on a mounted NTFS drive or whatsoever.  
If you don't want postgres to do that, change the `docker-compose.yml` to not mount a folder from your host system, but instead a persistent docker volume, like this:
```yaml
[...]
services:
  db:
    image: postgres:11.4
    [...]
    volumes:
      - spacedock-dev-db:/var/lib/postgresql/data # <-- change this to not mount a host folder, but a named volume
    [...]

networks:
  spacedock-net:
    driver: bridge

volumes:
  - spacedock-dev-db     # <-- Add it to the list of volumes at the end of `docker-compose.yml`.
```

### Stopping the server
```
docker-compose down
```
This will gracefully shut down all containers.
