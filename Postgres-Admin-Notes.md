# Install Postgres 9.4 on Centos 7

## Download and install with yum

Edit /etc/yum.repos.d/CentOS-Base.repo, [base] and [updates] sections, by appending

    exclude=postgresql*

Browse http://yum.postgresql.org and copy the right link to the rpm, then run

    yum localinstall http://yum.postgresql.org/9.4/redhat/rhel-6-x86_64/pgdg-centos94-9.4-1.noarch.rpm

Install postgres server

    yum install postgresql94-server`

## Initialize database services

The Postgres data directory is referenced in variable PGDATA. On my system

    -bash-4.2$ echo $PGDATA
    /var/lib/pgsql/9.4/data`
 
