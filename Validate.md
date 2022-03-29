Validate applied migrations against resolved ones (on the filesystem or classpath) to detect accidental changes that may prevent the schema(s) from being recreated exactly.

Validation fails if
* differences in migration names, types or checksums are found
* versions have been applied that aren't resolved locally anymore
* versions have been resolved that haven't been applied yet

![Validate](https://raw.githubusercontent.com/ttulka/flyway-ant-web/master/img/command-validate.png)

## Usage

```
<flyway:validate>
   <!-- See https://flywaydb.org/documentation/configuration/locations -->
   <locations>
       <location path="com.mycomp.project.migration"/>
       <location path="database/migrations"/>
   </locations>
</flyway:validate>
```

## Configuration

| Property | Default | Description |
| -------- | ------- | ----------- |
| url |  | (required) The jdbc url to use to connect to the database. |
| user |  | The user to use to connect to the database. |
| password |  | The password to use to connect to the database. |
| driver |  | The fully qualified classname of the jdbc driver to use to connect to the database. |
| connectRetries | 0 | The maximum number of retries when attempting to connect to the database. |
| initSql |  | The SQL statements to run to initialize a new database connection immediately after opening it. |
| callbacks |  | Comma-separated list of fully qualified class names of Callback implementations to use to hook into the Flyway lifecycle, or packages to scan for these classes. |
| encoding | UTF-8 | The encoding of Sql migrations. |
| group | false | Whether to group all pending migrations together in the same transaction when applying them (only recommended for databases with support for DDL transactions). |
| installedBy | current database user | The username that will be recorded in the schema history table as having applied the migration. |
| mixed | false | Whether to allow mixing transactional and non-transactional statements within the same migration. |
| outOfOrder | false | Allows migrations to be run “out of order”. |
| table | flyway_schema_history | The name of Flyway’s schema history table. |
| tablespace |  | The tablespace where to create the schema history table that will be used by Flyway. |
| schemas |  | Comma-separated case-sensitive list of schemas managed by Flyway. |
| defaultSchema | first schema | The default schema managed by Flyway. This schema will be the one containing the schema history table. Default: If schemas is specified, the first schema in that list. |
| createSchemas | true | Whether Flyway should attempt to create the schemas specified in the schemas property. |
| target | latest | The target version up to which Flyway should consider migrations. Migrations with a higher version number will be ignored. Special values: `current` and `latest`. |
| placeholderPrefix | ${ | The prefix of every placeholder. |
| placeholderSuffix | } | The suffix of every placeholder. |
| placeholderSeparator| : | The separator of every placeholder. |
| placeholderReplacement | true | Whether placeholders should be replaced. |
| skipDefaultCallbacks | false | Whether default built-in callbacks (sql) should be skipped. If `true`, only custom callbacks are used. |
| skipDefaultResolvers | false | Whether default built-in resolvers (sql and jdbc) should be skipped. If `true`, only custom resolvers are used. |
| validateMigrationNaming | false | Whether to ignore migration files whose names do not match the naming conventions. |
| validateOnMigrate | true | Whether to automatically call validate or not when running migrate. |
| failOnMissingLocations | false | Whether to fail if a location specified in the `flyway.locations` option doesn't exist. |
| licenseKey |  | (Flyway Teams) Your Flyway license key (FL01…). |
| cherryPick |  | (Flyway Teams) A Comma separated list of migrations that Flyway should consider when migrating, undoing, or repairing. Leave blank to consider all discovered migrations. |
| dryRunOutput | execute agains DB | (Flyway Teams) The file where to output the SQL statements of a migration dry run. If the file specified is in a non-existent directory, Flyway will create all directories and parent directories as needed. |
| errorOverrides |  | (Flyway Teams) Rules for the built-in error handler that let you override specific SQL states and errors codes in order to force specific errors or warnings to be treated as debug messages, info messages, warnings or errors. |
| batch | false | (Flyway Teams) Whether to batch SQL statements when executing them. |
| outputQueryResults | true | (Flyway Teams) Controls whether Flyway should output a table with the results of queries when executing migrations. |
| skipExecutingMigrations | false | (Flyway Teams) Whether Flyway should skip actually executing the contents of the migrations and only update the schema history table. |
| stream | false | (Flyway Teams) Whether to stream SQL migrations when executing them. Streaming doesn’t load the entire migration in memory at once. Instead each statement is loaded individually. |
| oracleSqlplus | false | (Flyway Teams) Enable Flyway’s support for Oracle SQL*Plus commands. |
| oracleSqlplusWarn | false | (Flyway Teams) Whether Flyway should issue a warning instead of an error whenever it encounters an Oracle SQL*Plus statement it doesn’t yet support. |
| ignoreFutureMigrations | false | Ignore future migrations when reading the schema history table. These are migrations that were performed by a newer deployment of the application that are not yet available in this version. |
| ignoreIgnoredMigrations | false | Ignore ignored migrations when reading the schema history table. |
| ignoreMissingMigrations | false | Ignore missing migrations when reading the schema history table. |
| ignorePendingMigrations | false | Ignore pending migrations when reading the schema history table. These are migrations that are available but have not yet been applied. |
| ignoreMigrationPatterns |  | (Flyway Teams) Ignore specified migrations during validate. |

## Sample configuration

```
<property name="flyway.driver" value="org.hsqldb.jdbcDriver"/>
<property name="flyway.url" value="jdbc:hsqldb:file:/db/flyway_sample"/>
<property name="flyway.user" value="SA"/>
<property name="flyway.password" value="mySecretPwd"/>
<property name="flyway.schemas" value="schema1,schema2,schema3"/>
<property name="flyway.table" value="schema_history"/>
<property name="flyway.locations" value="classpath:com.mycomp.db,db/mig,filesystem:/sql-mig"/>
<property name="flyway.sqlMigrationPrefix" value="Migration-"/>
<property name="flyway.repeatableSqlMigrationPrefix" value="RRR"/>
<property name="flyway.sqlMigrationSeparator" value="__"/>
<property name="flyway.sqlMigrationSuffixes" value="-OK.sql"/>
<property name="flyway.encoding" value="ISO-8859-1"/>
<property name="flyway.placeholderReplacement" value="true"/>
<property name="flyway.placeholders.aplaceholder" value="value"/>
<property name="flyway.placeholders.otherplaceholder" value="value123"/>
<property name="flyway.placeholderPrefix" value="#["/>
<property name="flyway.placeholderSuffix" value="]"/>
<property name="flyway.resolvers" value="com.mycomp.MyResolver,com.mycomp.OtherResolver"/>
<property name="flyway.skipDefaultResolvers" value="false"/>
<property name="flyway.callbacks" value="com.mycomp.MyCallback,com.mycomp.OtherCallback"/>
<property name="flyway.skipDefaultCallbacks" value="false"/>
<property name="flyway.target" value="1.1"/>
<property name="flyway.outOfOrder" value="false"/>
<property name="flyway.cleanOnValidationError" value="false"/>
<property name="flyway.ignoreMissingMigrations" value="false"/>
<property name="flyway.ignoreFutureMigrations" value="false"/>
```

## Sample output

```
[flyway:validate] Validated 4 migrations (execution time 00:00.038s)
```