# Install Postgres 9.4 on Centos 7

## Download and install with yum

Edit /etc/yum.repos.d/CentOS-Base.repo, [base] and [updates] sections, by appending

    exclude=postgresql*

Browse http://yum.postgresql.org and copy the right link to the rpm, then run

    yum localinstall http://yum.postgresql.org/9.4/redhat/rhel-6-x86_64/pgdg-centos94-9.4-1.noarch.rpm

Install postgres server

    yum install postgresql94-server

## Initialize database services

The Postgres data directory is referenced in variable PGDATA. On my system

    -bash-4.2$ echo $PGDATA
    /var/lib/pgsql/9.4/data

To start Postgres service, one can directly run the Postgres setup script
 
    /usr/pgsql-9.4/bin/postgresql94-setup initdb

or use system service utilities. When system V init script is available, run 

    service postgresql-9.4 start

If there's a systemd service manager, then run

    systemctl enable postgresql-9.4.service
    systemctl start postgresql-9.4.service

To remove Postgres 9.4, simply run

    yum erase postgresql94*

## Create database and user
Add a new database user, or a role, using the `createuser` command. A database can be created using `createdb` command within a legitimate db user account. However, some permission issues may arise if the user is not assigned appropriate roles to create a database. The following command creates a user with the ability to create new databases.

    createuser -d bai

## Server config
The server configuration file is located at `$PGDATA/postgresql.conf`, which contains lines of `key = value` pairs that controls some of the server behaviors.

## Client authentication config
The client authentication configuration file is located at `$PGDATA/pg_hba.conf`. Edit it to regulate how the database server can be accessed from local and remote hosts.


# Build from source code
Try ``make maintainer-clean'' if rebuild fails due to uncleaned generated files.
