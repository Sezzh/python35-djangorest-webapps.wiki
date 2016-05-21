# Database Setup

In order to create the database you must run with psql the "postgres_database_script_dev.sql"

    psql -h localhost -U postgres --file=postgres_database_script_dev.sql --variable=PASSWORDDB="'bebiteamo2016'" --variable=PROJECTUSER=webappsuser