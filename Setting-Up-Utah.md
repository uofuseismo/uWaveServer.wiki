# Utah

This walks through how to create the Utah database.  Some information is obscured.

## Create the database

    --- Step 1: Make the database
    --- Run as postgres user to create the UUSS waveforms database.
    DROP DATABASE IF EXISTS uwsltutahdb;
    CREATE DATABASE uwsltutahdb WITH TABLESPACE pg_default;
    \connect uwsltutahdb;
    --- In principle we can collect internally generated waveforms
    --- (i.e., UU and NP) and externally generated waveforms
    --- (e.g., US, IW, C0, NN).  
    DROP SCHEMA IF EXISTS utah;
    DROP SCHEMA IF EXISTS external;
    CREATE SCHEMA utah;
    CREATE SCHEMA external;
    --- This database heavily relies on the timescaledb. 
    --- You can check this took by typing \dx in psql 
    CREATE EXTENSION IF NOT EXISTS timescaledb;

    --- Since we may query by channel we can potentially
    --- improve query performance by skipping on the stream
    --- identifier.
    SET timescaledb.enable_chunk_skipping TO ON;

## Create the users

Note, you will have to update user names and passwords

    --- psql -f createUsers.sql --dbname=uwsltutahdb  
    --- Make sure roles can't do anything on database without explicit grant
    REVOKE CREATE ON SCHEMA public FROM PUBLIC;
    REVOKE ALL ON DATABASE uwsltutahdb FROM PUBLIC;

    DROP ROLE IF EXISTS uwsutah_read_write;
    DROP ROLE IF EXISTS uwsutah_read_only;
    DROP USER IF EXISTS uwsutah_generic_read_write_user; 
    DROP USER IF EXISTS uwsutah_generic_read_only_user;

    --- Create a read-write role
    CREATE ROLE uwsutah_read_write;
    GRANT CONNECT ON DATABASE uwsltutahdb TO uwsutah_read_write;
    GRANT USAGE, CREATE ON SCHEMA utah TO uwsutah_read_write;
    GRANT USAGE, CREATE ON SCHEMA external TO uwsutah_read_write;
    GRANT SELECT, INSERT, UPDATE, DELETE, REFERENCES ON ALL TABLES IN SCHEMA utah TO uwsutah_read_write;
    GRANT SELECT, INSERT, UPDATE, DELETE, REFERENCES ON ALL TABLES IN SCHEMA external TO uwsutah_read_write;
    --- Extend these privileges to future tables
    ALTER DEFAULT PRIVILEGES IN SCHEMA utah      GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO uwsutah_read_write;
    ALTER DEFAULT PRIVILEGES IN SCHEMA external GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO uwsutah_read_write;

    GRANT USAGE ON ALL SEQUENCES IN SCHEMA utah TO uwsutah_read_write;
    GRANT USAGE ON ALL SEQUENCES IN SCHEMA external TO uwsutah_read_write;
    GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA utah TO uwsutah_read_write;
    GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA external TO uwsutah_read_write;
    GRANT EXECUTE ON ALL PROCEDURES IN SCHEMA utah TO uwsutah_read_write;
    GRANT EXECUTE ON ALL PROCEDURES IN SCHEMA external TO uwsutah_read_write;


    --- Create a read-only role
    CREATE ROLE uwsutah_read_only;
    GRANT CONNECT ON DATABASE uwsltutahdb TO uwsutah_read_only;
    GRANT USAGE ON SCHEMA utah TO uwsutah_read_only;
    GRANT USAGE ON SCHEMA external TO uwsutah_read_only;
    GRANT SELECT ON ALL TABLES IN SCHEMA utah TO uwsutah_read_only;
    GRANT SELECT ON ALL TABLES IN SCHEMA external TO uwsutah_read_only;
    --- Alter privileges for future tables
    ALTER DEFAULT PRIVILEGES IN SCHEMA utah      GRANT SELECT ON TABLES TO uwsutah_read_only;
    ALTER DEFAULT PRIVILEGES IN SCHEMA external GRANT SELECT ON TABLES TO uwsutah_read_only;

    --- Users
    CREATE USER uwsutah_generic_read_write_user WITH PASSWORD 'CHANGE';
    CREATE USER uwsutah_generic_read_only_user  WITH PASSWORD 'CHANGE';
    --- Grant privileges to users
    GRANT uwsutah_read_write TO uwsutah_generic_read_write_user;
    GRANT uwsutah_read_only TO uwsutah_generic_read_only_user;
    --- uwsutah_generic_read_write_user will create new tables
    --- But we need to make sure the read-only user can also use these tables
    ALTER DEFAULT PRIVILEGES FOR USER uwsutah_generic_read_write_user IN SCHEMA public   GRANT SELECT ON TABLES TO uwsutah_generic_read_only_user;
    ALTER DEFAULT PRIVILEGES FOR USER uwsutah_generic_read_write_user IN SCHEMA utah     GRANT SELECT ON TABLES TO uwsutah_generic_read_only_user;
    ALTER DEFAULT PRIVILEGES FOR USER uwsutah_generic_read_write_user IN SCHEMA external GRANT SELECT ON TABLES TO uwsutah_generic_read_only_user;


# Create the stream identifier table

    --- psql -f createStreamsTables.sql --dbname=uwsltutahdb
    DROP TABLE IF EXISTS utah.streams CASCADE;
    DROP TABLE IF EXISTS external.streams CASCADE;

    --- It will be a lot more efficient to save an identifier in our data
    --- tables than an actual channel code which will typically be a varchar(16).
    --- Plus, this way we could write a small novel about the things that make
    --- up a NSCL code and incur negligible overhead.
    CREATE TABLE utah.streams(
        identifier SERIAL PRIMARY KEY,
        network TEXT NOT NULL,
        station TEXT NOT NULL,   
        channel TEXT NOT NULL,
        location_code TEXT NOT NULL,
        data_table_name TEXT NOT NULL,
        UNIQUE (network, station, channel, location_code, data_table_name)
    );

    CREATE TABLE external.streams(
        identifier SERIAL PRIMARY KEY, 
        network TEXT NOT NULL,
        station TEXT NOT NULL,
        channel TEXT NOT NULL,
        location_code TEXT NOT NULL,
        data_table_name TEXT NOT NULL,
        UNIQUE (network, station, channel, location_code, data_table_name)
    );

# Create a settings table

This table should be edited for your application.  It will set default retention intervals, etc.

    --- psql -f createSettingsTables.sql --dbname=uwsltutahdb
    DROP TABLE IF EXISTS utah.settings;
    DROP TABLE IF EXISTS external.settings;

    CREATE TABLE IF NOT EXISTS utah.settings(
      duration_interval_mus BIGINT CHECK(duration_interval_mus > 0),
      retention_interval_mus BIGINT CHECK(retention_interval_mus > 0),
      compression_interval_mus BIGINT CHECK(compression_interval_mus > 0)
    );

    INSERT INTO utah.settings(duration_interval_mus, retention_interval_mus, compression_interval_mus)
      VALUES (EXTRACT(EPOCH FROM INTERVAL '4 hours')*1e6::bigint,
              EXTRACT(EPOCH FROM INTERVAL '6 months')*1e6::bigint,
              EXTRACT(EPOCH FROM INTERVAL '1 days')*1e6::bigint);

    --- It isn't our job to save the data of other networks.
    CREATE TABLE IF NOT EXISTS external.settings(
      duration_interval_mus BIGINT CHECK(duration_interval_mus > 0),
      retention_interval_mus BIGINT CHECK(retention_interval_mus > 0),
      compression_interval_mus BIGINT CHECK(compression_interval_mus > 0)
    );

    INSERT INTO external.settings(duration_interval_mus, retention_interval_mus, compression_interval_mus)
      VALUES (EXTRACT(EPOCH FROM INTERVAL '4 hours')*1e6::bigint,
              EXTRACT(EPOCH FROM INTERVAL '7 days')*1e6::bigint,
              EXTRACT(EPOCH FROM INTERVAL '1 days')*1e6::bigint);

## Create stored procedures

## Ensure the settings took

    --- psql -f grantPrivileges.sql --dbname=uwsltutahdb
    --- Make sure roles can't do anything on database without explicit grant
    --- Create a read-write role
    GRANT CONNECT ON DATABASE uwsltutahdb TO uwsutah_read_write;
    GRANT USAGE, CREATE ON SCHEMA utah TO uwsutah_read_write;
    GRANT USAGE, CREATE ON SCHEMA external TO uwsutah_read_write;
    GRANT SELECT, INSERT, UPDATE, DELETE, REFERENCES ON ALL TABLES IN SCHEMA utah TO uwsutah_read_write;
    GRANT SELECT, INSERT, UPDATE, DELETE, REFERENCES ON ALL TABLES IN SCHEMA external TO uwsutah_read_write;
    --- Extend these privileges to future tables
    ALTER DEFAULT PRIVILEGES IN SCHEMA utah     GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO uwsutah_read_write;
    ALTER DEFAULT PRIVILEGES IN SCHEMA external GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO uwsutah_read_write;

    GRANT USAGE ON ALL SEQUENCES IN SCHEMA utah TO uwsutah_read_write;
    GRANT USAGE ON ALL SEQUENCES IN SCHEMA external TO uwsutah_read_write;
    GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA utah TO uwsutah_read_write;
    GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA external TO uwsutah_read_write; 
    GRANT EXECUTE ON ALL PROCEDURES IN SCHEMA utah TO uwsutah_read_write;
    GRANT EXECUTE ON ALL PROCEDURES IN SCHEMA external TO uwsutah_read_write;

    --- Create a read-only role
    GRANT CONNECT ON DATABASE uwsltutahdb TO uwsutah_read_only;
    GRANT USAGE ON SCHEMA utah TO uwsutah_read_only;
    GRANT USAGE ON SCHEMA external TO uwsutah_read_only;
    GRANT SELECT ON ALL TABLES IN SCHEMA utah TO uwsutah_read_only;
    GRANT SELECT ON ALL TABLES IN SCHEMA external TO uwsutah_read_only;
    --- Alter privileges for future tables
    ALTER DEFAULT PRIVILEGES IN SCHEMA utah     GRANT SELECT ON TABLES TO uwsutah_read_only;
    ALTER DEFAULT PRIVILEGES IN SCHEMA external GRANT SELECT ON TABLES TO uwsutah_read_only;

    --- Grant privileges to users
    --- GRANT uwsutah_read_write TO uwsutah_generic_read_write_user;
    --- GRANT uwsutah_read_only TO uwsutah_generic_read_only_user;
    --- uwsutah_read_write_user will create new tables
    --- But we need to make sure the read-only user can also use these tables
    ALTER DEFAULT PRIVILEGES FOR USER uwsutah_generic_read_write_user IN SCHEMA public   GRANT SELECT ON TABLES TO uwsutah_generic_read_only_user;
    ALTER DEFAULT PRIVILEGES FOR USER uwsutah_generic_read_write_user IN SCHEMA utah     GRANT SELECT ON TABLES TO uwsutah_generic_read_only_user;
    ALTER DEFAULT PRIVILEGES FOR USER uwsutah_generic_read_write_user IN SCHEMA external GRANT SELECT ON TABLES TO uwsutah_generuc_read_only_user;

