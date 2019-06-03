# Datenbank Informationen

## Umstellung zu PostgreSQL

* Ändern der Hibernate Konfiguration **hibernate.cfg.xml**
```
<property name="hibernate.connection.driver_class">org.postgresql.Driver</property>
<property name="hibernate.connection.url">jdbc:postgresql://localhost:*port*/*DBName*?serverTimezone=UTC</property>
<property name="hibernate.connection.username">*username*</property>
<property name="hibernate.connection.password">*password*</property>
<property name="hibernate.connection.autocommit">true</property>
<!-- SQL dialect -->
<property name="hibernate.dialect">org.hibernate.dialect.PostgreSQLDialect</property>
```
* Ändern der **build.sbt**
```
"org.postgresql" % "postgresql" % "9.4-1200-jdbc41", //hinzufuegen
```
* Ändern der Annotation in **Entity.java**
```
//@Column(columnDefinition = "BINARY(16)", nullable=false, unique = true) //auskommentieren
```
* Informationen: https://www.convert-in.com/mysql-to-postgres-types-mapping.htm