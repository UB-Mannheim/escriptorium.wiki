# eScriptorium for UB Mannheim

UB Mannheim tests _eScriptorium_ in its digitisation and OCR workflow.

## Installation

A test installation was done on the servers ocr-01 and ub-blade-10.

### Preconditions

* sufficient free disk space for /var/lib/containers
* sufficient free disk space for /var/tmp (19 GiB is not enough)
* tested with Debian bullseye, using Podman 3.3.1 from Debian bookworm instead of Docker

### Podman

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

## Links

* http://lectaurep.paris.inria.fr/document/117/part/2502/edit/ Demo instance
* https://gitlab.inria.fr/scripta/escriptorium/-/wikis/full-install Installation
* https://gitlab.inria.fr/scripta/escriptorium/-/wikis/docker-install Installation
* https://github.com/cltk/escriptorium-deploy Installation
* https://lectaurep.hypotheses.org/documentation/prendre-en-main-escriptorium Documentation (French)
* https://doi.org/10.1109/ICDARW.2019.10032 Publication
* https://lectaurep.hypotheses.org/documentation/de-transkribus-a-escriptorium Documentation (French)
