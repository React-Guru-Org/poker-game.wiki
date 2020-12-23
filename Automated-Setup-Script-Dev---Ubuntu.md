## Clone the code

```bash
# Clone the code in your /opt directory
cd ~
git clone https://github.com/Monadical-SAS/oddslingers.poker
sudo mv oddslingers.poker /opt
```

## Set environment variables

```bash
# Become root
sudo su -
# For Bash: add this line to ~/.bashrc or ~/.bash_profile
PATH=/opt/oddslingers.poker/bin:./node_modules/.bin:$PATH
```

```bash
export POSTGRES_USER=oddslingers
export POSTGRES_DB=oddslingers
```

## Run the script

Run the script setup-dev-ubuntu as root.

```bash
cd /opt/oddslingers.poker/bin
# Set `POSTGRES_HOST` to `localhost` in `./env/dev.env` file.
./setup-dev-ubuntu # or ./setup-dev-mac
```

## Start oddslingers
You can start oddslingers now by management command.

```bash
# For Bash: add this line to ~/.bashrc or ~/.bash_profile
PATH=/opt/oddslingers.poker/bin:./node_modules/.bin:$PATH

oddslingers start
```

Then visit the host to see your running development server!
Go to `oddslingers.l` and enjoy.