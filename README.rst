certbot-dns-netcup
==================

|Version| |License| |ImageSize|

netcup_ DNS Authenticator plugin for certbot_ (>= v2.7).

This plugin automates the process of completing a ``dns-01`` challenge by
creating, and subsequently removing, ``TXT`` records. It supports both the
`CCP API`_ (legacy domains) and the new v1 `netcup API`_ (for CloudDNS).

.. _netcup: https://www.netcup.de/
.. _certbot: https://certbot.eff.org/
.. _CCP API: https://www.netcup.com/en/helpcenter/documentation/domain/our-api
.. _netcup API: https://www.netcup.com/en/helpcenter/documentation/general/netcup-api


Installation
------------

There are several installation options, depending on your preferences:

pip
~~~

Install certbot + certbot-dns-netcup as a normal python package using::

    pip install certbot-dns-netcup

uv
~~

Install with ``uv`` as follows::

    uv tool install certbot --with certbot-dns-netcup

or run directly without prior installation::

    uvx --from certbot --with certbot-dns-netcup certbot [options...]

snap
~~~~

Install and connect certbot and certbot-dns-netcup as snaps::

    sudo snap install --classic certbot
    sudo snap install certbot-dns-netcup

    sudo snap set certbot trust-plugin-with-root=ok
    sudo snap connect certbot:plugin certbot-dns-netcup

docker
~~~~~~

The official docker image of this repository is available from
`docker.io/coldfix/certbot-dns-netcup`_ or
`ghcr.io/coldfix/certbot-dns-netcup`_, and can be pulled using either of::

    docker pull docker.io/coldfix/certbot-dns-netcup

    docker pull ghcr.io/coldfix/certbot-dns-netcup

.. _docker.io/coldfix/certbot-dns-netcup: https://hub.docker.com/r/coldfix/certbot-dns-netcup
.. _ghcr.io/coldfix/certbot-dns-netcup: https://github.com/coldfix/certbot-dns-netcup/pkgs/container/certbot-dns-netcup

or build the image from source using the included ``Dockerfile`` as follows::

    docker build -t coldfix/certbot-dns-netcup .

The image also works with rootless podman.


Usage
-----

The basic usage is as follows::

    certbot certonly \
      --authenticator dns-netcup \
      --dns-netcup-credentials /run/secrets/netcup.ini \
      [options...]

Check ``certbot certonly --help`` for a list of general parameters accepted by
certbot.

The plugin-specific parameters and the format of the credentials file are
described in the following. See `Usage Examples`_ for complete usage examples.


Plugin options
--------------

To start using DNS authentication for netcup, pass the following arguments on
certbot's command line:

======================================== =======================
``--authenticator dns-netcup``           | Select the authenticator plugin.
                                         | (Required)

``--dns-netcup-credentials FILE``        | Netcup credentials_ INI file.
                                         | (Required)

``--dns-netcup-propagation-seconds NUM`` | Waiting time for DNS to propagate before asking
                                         | the ACME server to verify the DNS record.
                                         | (Default: 900, Recommended: >= 600)

``--dns-netcup-login-retries NUM``       | Number of login retry attempts in case the
                                         | legacy netcup API client session times out.
                                         | (Default: 3, Recommended: >= 1)

``--dns-netcup-zone-name DOMAIN``        | Zone name to operate on (often second-level-domain).
                                         | Will be determined using brute-force
                                         | requests if not specified.
======================================== =======================

**NOTE:**
You may need to set an unexpectedly high propagation time (≥ 900 seconds) to
give the netcup DNS time to propagate the entries! This may be annoying when
calling certbot manually but should not be a problem in automated setups.
In exceptional cases, 20 minutes may be required. See `#28`_.

.. _#28: https://github.com/coldfix/certbot-dns-netcup/issues/28


Credentials
-----------

Use of this plugin requires a configuration file containing netcup API
credentials, obtained from your netcup `account page`_. You need a different
API key depending on whether your domains are managed by CloudDNS.

- If they are managed by CloudDNS (you will see a CloudDNS tab in the CCP when
  you click on the domain), you have to use an API key for the new API
  (section ``>_ API-Keys`` in your account page). See also: `netcup API`_.

- If they are **not** yet on CloudDNS, you have to use an API key for the
  legacy API (``Legacy API-Keys`` section). See also: `CCP API`_.

.. _account page: https://ccp.netcup.net/run/api.php

For the new netcup API (CloudDNS), the ``credentials.ini`` file looks like
this:

.. code-block:: ini

   dns_netcup_api_v1_key   = 0123456789abcdef0123456789abcdef01234567

For the legacy API (no CloudDNS), the ``credentials.ini`` has to contain these
entries:

.. code-block:: ini

   dns_netcup_customer_id  = 123456
   dns_netcup_api_key      = 0123456789abcdef0123456789abcdef01234567
   dns_netcup_api_password = abcdef0123456789abcdef01234567abcdef0123

Both sets of values can be present in the ``credentials.ini`` file. In this
case, the old API is used as fallback if your domains are not yet managed by
CloudDNS.

The path to this file can be provided interactively or using the
``--dns-netcup-credentials`` command-line argument. Certbot
records the path to this file for use during renewal, but does not store the
file's contents.

**CAUTION:** You should protect these API credentials as you would the
password to your netcup account. Users who can read this file can use these
credentials to issue arbitrary API calls on your behalf. Users who can cause
Certbot to run using these credentials can complete a ``dns-01`` challenge to
acquire new certificates or revoke existing certificates for associated
domains, even if those domains aren't being managed by this server.

Certbot will emit a warning if it detects that the credentials file can be
accessed by other users on your system. The warning reads "Unsafe permissions
on credentials configuration file", followed by the path to the credentials
file. This warning will be emitted each time Certbot uses the credentials file,
including for renewal, and cannot be silenced except by addressing the issue
(e.g., by using a command like ``chmod 600`` to restrict access to the file).


Usage examples
--------------

Host installation
~~~~~~~~~~~~~~~~~

To acquire a single certificate for both ``example.com`` and
``*.example.com``, waiting 1200 seconds (20min) for DNS propagation::

    certbot certonly \
      --authenticator dns-netcup \
      --dns-netcup-credentials ~/.secrets/certbot/netcup.ini \
      --dns-netcup-propagation-seconds 1200 \
      --keep-until-expiring --non-interactive --expand \
      --server https://acme-v02.api.letsencrypt.org/directory \
      --agree-tos --email webmaster@example.com \
      -d 'example.com' \
      -d '*.example.com'

Docker
~~~~~~

Run the container as follows::

    docker run --rm \
      -v /var/lib/letsencrypt:/var/lib/letsencrypt \
      -v /etc/letsencrypt:/etc/letsencrypt \
      -v /var/log/letsencrypt:/var/log/letsencrypt \
      -v /etc/letsencrypt/secrets:/run/secrets:ro \
      --cap-drop=all \
      coldfix/certbot-dns-netcup certbot certonly \
        --authenticator dns-netcup \
        --dns-netcup-credentials /run/secrets/netcup.ini \
        --dns-netcup-propagation-seconds 1200 \
        --keep-until-expiring --non-interactive --expand \
        --server https://acme-v02.api.letsencrypt.org/directory \
        --agree-tos --email "webmaster@example.com" \
        -d example.com -d '*.example.com'

Place your credentials_ in ``/etc/letsencrypt/secrets/netcup.ini``. You may
want to change the mounted host directories to local directories where the
certificates and configuration should be stored.


Rootless Podman
~~~~~~~~~~~~~~~

Set up a persistent directory where your certbot configuration will be kept::

    CERTBOT_HOME="$HOME/.local/share/certs/example.com"

    mkdir -p "$CERTBOT_HOME"/{config,work,logs,secrets}

Then place your credentials_ in ``$CERTBOT_HOME/secrets/netcup.ini`` and
restrict permissions::

    chmod 600 "$CERTBOT_HOME/secrets/netcup.ini"

To request a certificate for both ``example.com`` and ``*.example.com``,
replace the domain names and email address below::

    podman run --rm \
      --cap-drop=all \
      -v "$CERTBOT_HOME/config:/etc/letsencrypt:Z" \
      -v "$CERTBOT_HOME/work:/var/lib/letsencrypt:Z" \
      -v "$CERTBOT_HOME/logs:/var/log/letsencrypt:Z" \
      -v "$CERTBOT_HOME/secrets:/run/secrets:ro,Z" \
      docker.io/coldfix/certbot-dns-netcup:latest \
      certbot certonly \
        --authenticator dns-netcup \
        --dns-netcup-credentials /run/secrets/netcup.ini \
        --dns-netcup-propagation-seconds 1200 \
        --cert-name example.com \
        --non-interactive \
        --agree-tos \
        --email admin@example.com \
        -d example.com \
        -d '*.example.com'

The ``:Z`` mount option handles SELinux labeling on systems such as Fedora.

The certificate and private key are available on the host at
``$CERTBOT_HOME/config/live/example.com/fullchain.pem`` and
``$CERTBOT_HOME/config/live/example.com/privkey.pem``.

Certificate renewal
~~~~~~~~~~~~~~~~~~~

For certificate renewal, you can rerun the same command in the same
environment (e.g. docker + mounts) as was used during the initial request.

However, since certbot remembers the authenticator and credentials path,
the following is enough as well::

    certbot renew --non-interactive

For the podman example above, the full command would be::

    podman run --rm \
      --cap-drop=all \
      -v "$CERTBOT_HOME/config:/etc/letsencrypt:Z" \
      -v "$CERTBOT_HOME/work:/var/lib/letsencrypt:Z" \
      -v "$CERTBOT_HOME/logs:/var/log/letsencrypt:Z" \
      -v "$CERTBOT_HOME/secrets:/run/secrets:ro,Z" \
      docker.io/coldfix/certbot-dns-netcup:latest \
      certbot renew --non-interactive

Schedule renewal regularly, and reload your web server after a certificate
is renewed, e.g. using ``--deploy-hook "systemctl reload nginx"``.


.. Badges:

.. |Version| image::   https://img.shields.io/pypi/v/certbot-dns-netcup.svg
   :target:            https://pypi.org/project/certbot-dns-netcup
   :alt:               Version

.. |License| image::   https://img.shields.io/pypi/l/certbot-dns-netcup.svg
   :target:            https://github.com/coldfix/certbot-dns-netcup/blob/master/LICENSE.txt
   :alt:               License: Apache

.. |ImageSize| image:: https://img.shields.io/docker/image-size/coldfix/certbot-dns-netcup
   :target:            https://hub.docker.com/r/coldfix/certbot-dns-netcup
   :alt:               Docker image size
