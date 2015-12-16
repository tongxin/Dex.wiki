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

