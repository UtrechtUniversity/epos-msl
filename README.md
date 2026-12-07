# EPOS-MSL catalog

This repository contains the [Docker Compose](https://docs.docker.com/compose/) setup for
the [EPOS-MSL metadata catalog](https://epos-msl.uu.nl/about), as well as the [Ansible](https://docs.ansible.com)
playbook for deploying the application to a server.

## Design

EPOS-MSL is based on [CKAN](https://www.ckan.org). It uses several modules / extensions to customize CKAN for the EPOS catalog.

### MSL CKAN extension

The [MSL CKAN core extension](https://github.com/UtrechtUniversity/msl_ckan_core) contains specific settings and configuration
for the EPOS MSL catalog.

### MSL CKAN Util extension

The [MSL CKAN util extension](https://github.com/UtrechtUniversity/msl_ckan_util) contains functionality used in the EPOS catalog
that can be reused in other catalogs, specifically custom facets and repeating fields.

## Requirements

### Requirements for local development (Docker setup)

* [Docker Compose](https://docs.docker.com/compose/)
* The images have been developed for the amd64 architecture

### Requirements for deploying to server

* [Ansible](https://docs.ansible.com/ansible/intro_installation.html) (>= 2.9)
* [Vagrant](https://www.vagrantup.com/docs/installation/) (2.x - only for local VM)
* Enterprise Linux 9 (e.g. AlmaLinux or RHEL)
* The images have been developed for the amd64 architecture

## Local development in containers (Docker)

If you use Windows, ensure that core.autocrlf is set to false in your git client before you clone the EPOS-MSL
repository: _git config --global core.autocrlf false_ Otherwise the Docker images may not work due to line
ending changes.

### Local mount setup

To easily develop locally the development docker compose setup uses a local mount for the msl_api repository. To enable this and other development specific settings a specific development docker compose file is used. Before proceeding with the docker setup the following steps have to be completed:

In the local msl_api checkout
Copy the .env file 
```
cp .env.development .env
```

In the `docker/.env` file, set the following settings to reflect your local setup.
Environment setting `WWW_USERID` should contain the UID of the user you work with in WSL. To see this UID run the following command:
```
id -u
```

If you run the development setup, the path to your local clone of the `msl_api` source code should be configured
using the `DEV_MSLAPI_DIR` parameter in the `.env` file. The default setting is: `./../../msl_api`

### Building the images

If you want to test any local updates, you need to re-build the images:

```
cd docker
./build-local-images.sh
```

### Running the application using Docker

First add an entry to your `/etc/hosts` file (or equivalent) so that queries for the development setup
interface resolve to your loopback interface. For example:

```
127.0.0.1 epos-msl.ckan
```

Unless you want to build the images locally (see above), you need to pull them from the registry:

```
cd docker
docker compose pull
```


To start the containers for testing purposes:
```
docker compose up
```

To start the containers in development mode:
```
docker compose -f docker-compose.dev.yml up
```

Then wait until CKAN and MSL-API have started. This may take a couple of minutes. Navigate to
<https://epos-msl.ckan:18443> in your browser. The development setup runs with
self-signed certificates, so you'll need to accept the security warning in your browser.

## Local development VM

First create the VMs using Vagrant:

```bash
vagrant up
```

On a Windows host, first SSH into the Ansible controller virtual machine (skip this step on GNU/Linux or macOS):
```bash
vagrant ssh epos-msl-controller
cd ~/epos-msl
```

Deploy EPOS-MSL to development virtual machine:
```bash
ansible-playbook playbook.yml
```

Add the following host to /etc/hosts (GNU/Linux or macOS) or %SystemRoot%\System32\drivers\etc\hosts (Windows):
```
192.168.60.10 epos-msl.ckan.test
```

Then wait until CKAN and MSL-API have started. This may take a couple of minutes. Navigate to
<https://epos-msl.ckan.test> in your browser. The development setup runs with
self-signed certificates, so you'll need to accept the security warning in your browser.


## MSL-API operations

### Queue worker

MSL-API uses Redis (container `mslapi_redis`) for its job queue and cache. By default (`docker-compose.yml`),
the MSL-API web server and queue worker run in the same container (`mslapi_web`). The alternative setup in
`docker-compose-separate-msl-api.yml` runs the queue worker in a separate container (`mslapi_worker`). Both
containers share the MSL-API application directory, including its configuration and local storage.
When deploying with Ansible, the separate setup can be enabled using the `epos_msl_mslapi_separate_worker`
parameter.

### Seeding test admin panel account(s)

The MSL-API component contains a specific seeder for adding admin accounts. The account credentials can be
adjusted using the `epos_msl_admin_account_data` Ansible parameter. You need to run the UserSeeder to import
these accounts into MSL-API:

```bash
docker exec -it mslapi_web /bin/bash
cd /var/www/msl_api
sudo -u www-data php artisan db:seed --class=UserSeeder
```

You should now be able to login to the admin panel.


### Restarting the queue processor

After changing settings in the MSL-API .env file, please reload the configuration and terminate horizon:

```bash
docker exec -it mslapi_web /bin/bash
cd /var/www/msl_api
sudo -u www-data php artisan config:cache
sudo -u www-data php artisan horizon:terminate
```

Supervisor will make sure that Horizon restarts, including the new configuration.

### Sending a test email

In order to test the email settings, you can send a test email from MSL-API:

```bash
docker exec -it mslapi_web /bin/bash
cd /var/www/msl_api
sudo -u www-data php artisan app:test-mail some.email.address@organization.com
```

## Deploying the application to a server

In order to deploy the application to a server, create a custom Ansible configuration and
provide settings for the parameters listed in the section below.

### Database of MSL-API

MSL-API uses a PostgreSQL 18 database, which runs in the `mslapi_db` container. Earlier
versions of the catalog used MySQL for this database. The PostgreSQL database is stored in a
new Docker volume, so the data of an existing installation is not migrated automatically, and
database backups from the MySQL period cannot be restored using `restore.sh`. The
`epos_msl_mysql_root_password` setting has been replaced by `epos_msl_mslapi_db_admin_password`.

### Configuration parameters

The main Ansible configuration parameters are:

|Setting                                 | Meaning                                                              |
|----------------------------------------|----------------------------------------------------------------------|
|epos_msl_ckan_database_password         | CKAN database password                                               |
|epos_msl_host_name                      | Hostname of the application that users connect to                    |
|epos_msl_host_ip                        | IP address that the application will run on                          |
|epos_msl_host_port                      | TCP port that the application will run on                            |
|epos_msl_mslapi_db_admin_password       | PostgreSQL superuser password of the MSL-API database                |
|epos_msl_mslapi_db_password             | MSL-API database password                                            |
|epos_msl_fast_api_token                 | FastAPI token for MSL-API                                            |
|epos_msl_www_userid                     | UID of local MSL-API development user - only relevant for development mode|
|epos_msl_mta_role                       | Type of MTA: use mailpit for local setup; postfix for production     |
|epos_msl_postfix_relayhost_fqdn         | Postfix relay mail server name                                       |
|epos_msl_postfix_relayhost_port         | Postfix: TCP port of mail server to use                              |
|epos_msl_postfix_relayhost_username     | Postfix: username on relay mail server (if authentication enabled)   |
|epos_msl_postfix_relayhost_password     | Postfix: password on relay mail server (if authentication enabled)   |
|epos_msl_postfix_relayhost_auth_enabled | Postfix: enable authentication (yes/no, default: yes)                |
|epos_msl_postfix_relayhost_tls_enabled  | Postfix: whether to use TLS (yes/no, default: yes)                   |
|epos_msl_postfix_myhostname             | Postfix: own server name to send in EHLO/HELO messages               |
|epos_msl_postfix_origin                 | Postfix: origin domain                                               |
|epos_msl_mail_from_address              | Sender address to use for mail messages                              |
|epos_msl_cert_mode                      | Currently supported modes: selfsigned or static                      |
|epos_msl_static_cert                    | TLS certificate for reverse proxy (if static mode is selected)       |
|epos_msl_static_cert_key                | TLS certificate key for rev proxy (if static mode is selected)       |
|epos_msl_admin_account_data             | MSL-API admin accounts, in CSV format (name;email;password hash)     |
|epos_msl_tracking_enabled               | Boolean value that indicates whether page view tracking using Matomo has been enabled (default: false) |
|epos_msl_tracking_matomo_host           | Hostname of Matomo server for page view tracking                     |
|epos_msl_tracking_matomo_site_id        | Site ID of EPOS-MSL catalog in Matomo (default 1)                    |
|epos_msl_tracking_matomo_token          | API token for Matomo                                                 |
|epos_msl_allow_indexing                 | Whether to tell crawlers that indexing catalog contents is permitted ("true"/"false", default: "true") |
|epos_msl_mslapi_separate_worker         | Whether to run the MSL-API queue worker in a separate container (default: false) |
|epos_msl_mslapi_queue_retry_after       | Seconds after which MSL-API retries a queued job that is still being processed. Should be larger than the longest job timeout of 600 seconds (default: 660) |

## License

This project is licensed under the GPL-v3 license.
The full license can be found in [LICENSE](LICENSE).
