```
export LANG=C.UTF-8

# Installation Debian Pakete.
sudo apt update
sudo apt upgrade
sudo apt install --yes vim htop git curl tmux postgresql postgresql-contrib libpq-dev redis-server netcat-traditional jpegoptim pngcrush gfortran libopenblas-dev liblapack-dev libvips npm sudo
sudo apt install --yes --no-install-recommends make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev

# Start Systemdienste.
sudo service postgresql start
sudo service redis-server start

# Datenbankbenutzer anlegen.
sudo -u postgres createuser -s $USER

# Datenbank anlegen.
createdb escriptorium

# Pyenv holen und einrichten.
curl https://pyenv.run | bash

sed -Ei -e '/^([^#]|$)/ {a \
export PYENV_ROOT="$HOME/.pyenv"
a \
export PATH="$PYENV_ROOT/bin:$PATH"
a \
' -e ':a' -e '$!{n;ba};}' ~/.profile
echo 'eval "$(pyenv init --path)"' >>~/.profile
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
cat <<'EOT' >> ~/.bashrc
export DJANGO_SETTINGS_MODULE=escriptorium.local_settings
EOT

# Hier ab- und wieder anmelden. Dann weiter wie folgt.

```