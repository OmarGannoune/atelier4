# Getudiants — Distributed Java EE Student Management

Getudiants is a Java EE web application for managing students, modules and grades. The project uses a distributed architecture: EJB3 for business logic, JPA for persistence, and an MVC web layer built with Servlets and JSP.

## Key Technologies

- Application server: WildFly  
- Business layer: EJB 3.x (Stateless session beans)  
- Persistence: JPA 3.x (Hibernate)  
- Database: MySQL 8  
- Web (MVC): Servlets 6.0, JSP 3.1  
- Build: Maven  
- Platform: Jakarta EE 10  
- Java: JDK 17+

## Prerequisites

- JDK 17 or newer  
- Maven 3.6+  
- MySQL server (reachable at localhost:3306)  
- WildFly application server

## Database setup

Run the following SQL to create the database and tables:

```sql
CREATE DATABASE IF NOT EXISTS Getudiants;
USE Getudiants;

CREATE TABLE Etudiant (
    id_etudiant INT PRIMARY KEY AUTO_INCREMENT,
    nom VARCHAR(100) NOT NULL,
    prenom VARCHAR(100) NOT NULL,
    cne VARCHAR(20) UNIQUE NOT NULL,
    adresse VARCHAR(255),
    niveau VARCHAR(50)
);

CREATE TABLE Module (
    id_module INT PRIMARY KEY AUTO_INCREMENT,
    nom_module VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Suivie (
    id_suivie INT PRIMARY KEY AUTO_INCREMENT,
    id_etudiant INT NOT NULL,
    id_module INT NOT NULL,
    note DECIMAL(4, 2),
    date_evaluation DATE,
    FOREIGN KEY (id_etudiant) REFERENCES Etudiant(id_etudiant) ON DELETE CASCADE,
    FOREIGN KEY (id_module) REFERENCES Module(id_module) ON DELETE CASCADE,
    UNIQUE KEY unique_suivie (id_etudiant, id_module)
);
```

## WildFly configuration

The app expects a JTA datasource in WildFly. Steps:

1. Copy the MySQL Connector/J JAR into WildFly (for example, `WILDFLY_HOME/standalone/deployments/` or install as a module).  
2. Start WildFly (`WILDFLY_HOME/bin/standalone.sh`).  
3. Open admin console: http://localhost:9990 → Configuration → Subsystems → Datasources & Drivers → Datasources → Add.  
4. Create a non-XA datasource. Recommended values:
   - Name: MySqlDS (or any name)
   - JNDI Name: java:/mysql  (must match persistence.xml)
   - Driver: MySQL driver added previously
   - Connection URL: jdbc:mysql://localhost:3306/Getudiants
   - Username / Password: your MySQL credentials  
5. Test connection then save.

## persistence.xml (EJB module)

Ensure the EJB module's persistence.xml (src/main/resources/META-INF/) references the datasource JNDI:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="3.1"
    xmlns="jakarta.ee/xml/ns/persistence"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="jakarta.ee/xml/ns/persistence https://jakarta.ee/xml/ns/persistence/persistence_3_1.xsd">
  <persistence-unit name="cnx" transaction-type="JTA">
    <jta-data-source>java:/mysql</jta-data-source>
    <properties>
      <property name="hibernate.hbm2ddl.auto" value="update"/>
      <property name="jakarta.persistence.schema-generation.database.action" value="none"/>
    </properties>
  </persistence-unit>
</persistence>
```

Adjust jta-data-source if you named your datasource differently.

## Build

From the project root (or per module), run:

```bash
mvn clean install
```

This produces:
- EJB module JAR (e.g. getudiants-ejb-1.0-SNAPSHOT.jar)
- Web module WAR (e.g. ejbWeb-1.0-SNAPSHOT.war)

## Deployment

1. Start WildFly.  
2. Copy both the EJB JAR and the Web WAR into `WILDFLY_HOME/standalone/deployments/`.  
3. Monitor server logs — WildFly will hot-deploy the artifacts.

## App URLs (default context)

Assuming the web artifact context is `ejbWeb-1.0-SNAPSHOT`:

- Home: http://localhost:8080/ejbWeb-1.0-SNAPSHOT/  
- Students list: http://localhost:8080/ejbWeb-1.0-SNAPSHOT/etudiant?action=list  
- Modules list: http://localhost:8080/ejbWeb-1.0-SNAPSHOT/module?action=list  
- Grades (Suivie): http://localhost:8080/ejbWeb-1.0-SNAPSHOT/suivie?action=list

## Project layout

EJB module (getudiants-ejb)
- Entities: com.fstt.entities
  - Etudiant.java
  - Module.java
  - Suivie.java
- Business interface / bean: com.fstt.services
  - GestionScolariteRemote.java
  - GestionScolariteEJB.java

Web module (ejbWeb)
- Controllers (Servlets): ma.fstt.ejbweb.controllers
  - EtudiantController.java (/etudiant)
  - ModuleController.java (/module)
  - SuivieController.java (/suivie)
- Views: JSP files under src/main/webapp (list and form pages for each entity)
