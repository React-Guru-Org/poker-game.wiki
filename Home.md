
♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑<br>
♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡♥️🂱♣️🃑♦️🃁♠️🂡
# Oddslingers

<img src="https://labs.oddslingers.com/static/oddslingers.png" alt="Oddslingers logo"/>

OddSlingers is an online poker platform. 

***


Welcome to the Oddslingers documentation!

## Quickstart

  ```bash
git clone https://github.com/Monadical-SAS/oddslingers.poker.git
cd oddslingers.poker

# Add to /etc/hosts  ->   127.0.0.1    oddslingers.l 

docker-compose run django ./manage.py migrate
docker-compose run django ./manage.py createsuperuser
docker-compose up

# Open http://oddslingers.l
  ```

## Commands

From here, you could begin to do changes in the codebase and to run these commands for developing tasks:

```bash
# For installing yarn packages
docker-compose run --rm django oddslingers yarn_install

# For testing
docker-compose run --rm django oddslingers testpy
docker-compose run --rm django oddslingers testjs

# For linting
docker-compose run --rm django oddslingers lintpy
docker-compose run --rm django oddslingers lintjs

# For rebuilding docker images and update the python packages
docker-compose build
```

Some useful docker-compose commands:
```bash
# Start the stack
docker-compose start

# Stop the stack
docker-compose stop

# List the services
docker-compose ps

# Init the stack
docker-compose up

# Destroy the stack (This delete the docker containers)
docker-compose down
```


You can get more information about docker-compose running in [[Docker Compose]] page.

## Getting Started:

 - [Setup: Dev](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Setup:-Dev)
 - [Layers of the Stack](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Layers-of-the-Stack)
 - [Quickstart & Common Tasks](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Common-Tasks)

## Getting into it:
 - [Project Directory Structure](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Folder-Locations)
 - [Configuration](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Configuration)
 - [Running Tests & Linters](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Running-Tests)
 - [Dependency Documentation](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Dependency-Documentation)
 - [Debugging & Profiling Tools](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Debugging-and-Profiling)
 - [Git Flow & Making Pull Requests](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Git-Flow)
 - [Deploying](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Production-Environment#common-tasks)
 - [Style Guide](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Style-Guide)

## The heart of it:
 - [Game Engine Documentation](https://github.com/Monadical-SAS/oddslingers.poker/wiki/Game-Engine)



For more info explore the topics in the sidebar to the right... ➡