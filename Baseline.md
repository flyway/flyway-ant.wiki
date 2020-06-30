Baselines an existing database, excluding all migrations up to and including baselineVersion.

![Baseline](https://raw.githubusercontent.com/ttulka/flyway-ant-web/master/img/command-baseline.png)

## Usage

```
<flyway:baseline />
```

## Configuration

| Attribute | Required | Default | Description |
| --------- | -------- | ------- | ----------- |
| url | YES |  | The jdbc url to use to connect to the database |
| driver | NO | *Auto-detected based on url* | The fully qualified classname of the jdbc driver to use to connect to the database |
| user | NO |  | The user to use to connect to the database |
| password | NO |  | The password to use to connect to the database |
| connectRetries | NO | 0 | The maximum number of retries when attempting to connect to the database. After each failed attempt, Flyway will wait 1 second before attempting to connect again, up to the maximum number of times specified by connectRetries. |
| initSql | NO | *none* | The SQL statements to run to initialize a new database connection immediately after opening it. |
| schemas | NO | *The default schema for the database connection* | Case-sensitive list of schemas managed by Flyway.<br/> The first schema in the list will be automatically set as the default one during the migration. It will also be the one containing the metadata table. |
| createSchemas | NO | true | Whether Flyway should attempt to create the schemas specified in the schemas property. |
| table | NO | schema_version | The name of Flyway&#x27;s metadata table.<br/>By default (single-schema mode) the metadata table is placed in the default schema for the connection provided by the datasource.<br/>When the *flyway.schemas* property is set (multi-schema mode), the metadata table is placed in the first schema of the list. |
| callbacks | NO |  | Fully qualified class names of <a href="https://flywaydb.org/documentation/api/javadoc/org/flywaydb/core/api/callback/FlywayCallback">FlywayCallback</a> implementations to use to hook into the Flyway lifecycle. |
| skipDefaultCallbacks | NO | false | Whether default built-in callbacks (sql) should be skipped. If true, only custom callbacks are used. |
| validateMigrationNaming | NO | false | Whether to ignore migration files whose names do not match the naming conventions. If false, files with invalid names are ignored and Flyway continues normally. If true, Flyway fails fast and lists the offending files. |
| baselineVersion | NO | 1 | The version to tag an existing schema with when executing baseline |
| baselineDescription | NO | <nobr>&lt;&lt; Flyway Baseline &gt;&gt;</nobr> | The description to tag an existing schema with when executing baseline |
| classpath | NO |  | The Ant classpath used to load the JDBC driver and the migrations |
| classpathref | NO |  | The Ant classpath reference used to load the JDBC driver and the migrations |
| licenseKey | NO | *none* | (Flyway Pro only) Flyway's license key. |

## Sample configuration

```
<property name="flyway.driver" value="org.hsqldb.jdbcDriver"/>
<property name="flyway.url" value="jdbc:hsqldb:file:/db/flyway_sample"/>
<property name="flyway.user" value="SA"/>
<property name="flyway.password" value="mySecretPwd"/>
<property name="flyway.schemas" value="schema1,schema2,schema3"/>
<property name="flyway.table" value="schema_history"/>
<property name="flyway.callbacks" value="com.mycomp.MyCallback,com.mycomp.OtherCallback"/>
<property name="flyway.skipDefaultCallbacks" value="false"/>
<property name="flyway.baselineVersion" value="1.0"/>
<property name="flyway.baselineDescription" value="Base Migration"/>
```

## Sample output

```
[flyway:baseline] Creating Metadata table: schema_version (Schema: PUBLIC)
[flyway:baseline] Schema baselined with version: 1
```