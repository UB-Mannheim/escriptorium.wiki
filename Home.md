# eScriptorium for UB Mannheim

UB Mannheim tests _eScriptorium_ in its digitisation and OCR workflow.
The test installation is available [online](https://ub-blade-10.bib.uni-mannheim.de/escriptorium/).

## Installation

A test installation was done on the servers ocr-01 and ub-blade-10.

### Preconditions

* tested with Debian bullseye

### Podman

#### Preconditions

* using Podman 3.3.1 from Debian bookworm instead of Docker
* sufficient free disk space for /var/lib/containers
* sufficient free disk space for /var/tmp (19 GiB is not enough)

#### Running with docker-compose (root)

This did not work and was not examined closer.

    sudo apt install podman
    sudo systemctl start podman
    python3 -m venv ~/venv
    source ~/venv/bin/activate
    pip install docker-compose

    docker-compose up -d --build

#### Running with podman-compose (no root)

This seems to work, but required a [patch for podman-compose](https://github.com/containers/podman-compose/pull/305).
Meanwhile that patch was accepted, so it is no longer necessary to apply it locally.

podman-compose does not get unqualified container images from docker.io by default,
but `docker-compose.yml` for eScriptorium contains several such entries.
Therefore either change these entries to qualified ones or add the line
`unqualified-search-registries = ['docker.io']` to /etc/containers/registries.conf.

    python3 -m venv ~/venv
    source ~/venv/bin/activate

    # The stable podman-compose from PyPI fails.
    # See https://github.com/containers/podman-compose/issues/235.
    pip install podman-compose
    podman-compose up -d --build

    # The suggested newer version of podman-compose works,
    # but requires a recent version of podman (>= 3.3.0).
    pip install https://github.com/containers/podman-compose/archive/devel.tar.gz
    podman-compose up -d --build

#### Open issues

The installation with Podman works, but it was not possible to use it behind a web proxy in a non-root URL.

### Full installation

This is the current installation which works on https://ocr-bw.bib.uni-mannheim.de/escriptorium/.

It is based on the official [instructions for a full installation](https://gitlab.inria.fr/scripta/escriptorium/-/wikis/full-install).

#### Preconditions

The Python modules used by eScriptorium require Python 3.7 which is not provided by Debian bullseye.
Therefore it is necessary to build your own Python 3.7 and use that for the installation.

#### Installation

```
git clone git@gitlab.inria.fr:scripta/escriptorium.git
cd escriptorium

python3.7 -m venv venv3.7
source venv3.7/bin/activate
pip install --upgrade pip setuptools
pip install -r app/requirements.txt
pip install -r app/requirements-dev.txt

export DJANGO_SETTINGS_MODULE=escriptorium.local_settings

```

#### Running

```
export DJANGO_SETTINGS_MODULE="escriptorium.local_settings"
celery -A escriptorium worker --loglevel DEBUG --hostname ub-blade-10.bib.uni-mannheim.de &
sleep 20
python manage.py runserver --settings escriptorium.local_settings
```

## Open issues

* Running a full installation with Apache2 and WSGI does not work because Debian bullseye provides a `libapache2-mod-wsgi-py3` based on Python 3.9 instead of the require 3.7.

* Running in a non root URL does not work correctly.

## Closed issues

The following error was caused by a wrong column `line_offset` in database table `core_documents`. Removing that column fixed the issue.

```
psycopg2.IntegrityError: FEHLER:  NULL-Wert in Spalte »line_offset« von Relation »core_document« verletzt Not-Null-Constraint
DETAIL:  Fehlgeschlagene Zeile enthält (1, Max Mustermann, 0, 2021-10-19 11:15:05.445587+02, 2021-10-19 11:15:05.445608+02, 1, null, ltr, 86, 2, null).
```

Sending e-mails with the full installation requires valid settings for `ADMINS`, `DEFAULT_FROM_EMAIL`, `EMAIL_BACKEND` and `EMAIL_HOST`:

```
ADMINS = ['Administrator <admin@bib.uni-mannheim.de>']
DEFAULT_FROM_EMAIL = 'noreply@bib.uni-mannheim.de'
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'localhost'
```

### Running with Debian bookworm

The installation with the default Python 3.11 fails:
```
ImportError: cannot import name 'formatargspec' from 'inspect' (/usr/lib/python3.11/inspect.py)
```

It is currently not possible to run eScriptorium with Python 3.11.
Add Debian sid to the list of apt sources.
Then use a [hack to get python3.10-distutils](https://groups.google.com/g/linux.debian.bugs.dist/c/rlrQZIolVm0/m/E5XeIs0oAgAJ) before running
```
apt update
apt install python3.10-dev python3.10-venv
```

With Python3.10 the installation works.

## Links

* http://lectaurep.paris.inria.fr/document/117/part/2502/edit/ Demo instance
* https://gitlab.inria.fr/scripta/escriptorium/-/wikis/full-install Installation
* https://gitlab.inria.fr/scripta/escriptorium/-/wikis/docker-install Installation
* https://github.com/cltk/escriptorium-deploy Installation
* https://lectaurep.hypotheses.org/documentation/prendre-en-main-escriptorium Documentation (French)
* https://doi.org/10.1109/ICDARW.2019.10032 Publication
* https://lectaurep.hypotheses.org/documentation/de-transkribus-a-escriptorium Documentation (French)
