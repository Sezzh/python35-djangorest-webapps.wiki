# Database Setup

In order to create the database you must run with psql the "postgres_database_script_dev.sql"

    $ psql -h localhost -U postgres --file=postgres_database_script_dev.sql --variable=DBNAME=the_name_of_your_db --variable=PASSWORDDB="'your_password'" --variable=PROJECTUSER=the_user_for_db