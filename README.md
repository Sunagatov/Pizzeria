<div align="center">
  <h1>Pizzeria</h1>
  <p><strong>🍕 Track a pizza order from the customer’s request to the pizza maker who prepares it.</strong></p>
  <p>
    <a href="#run-locally">🚀 Run locally</a> ·
    <a href="src/main/java/servlets/AddOrder.java">🧾 Order handler</a> ·
    <a href="#project-layout">🗂️ Layout</a> ·
    <a href="https://github.com/Sunagatov/Pizzeria/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="pom.xml"><img alt="Java Servlets" src="https://img.shields.io/badge/Java_Servlets-B45309?style=flat-square"></a>
    <a href="pom.xml"><img alt="HSQLDB" src="https://img.shields.io/badge/HSQLDB-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://github.com/Sunagatov/Pizzeria/releases/latest"><img src="https://img.shields.io/github/v/release/Sunagatov/Pizzeria?style=flat-square&amp;logo=github&amp;label=Release" alt="Latest release"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

> 🕰️ **2017 project.** The instructions use the original toolchain. Use an isolated local environment.

<a name="release-files"></a>

## 📦 Release downloads

[Download the WAR](https://github.com/Sunagatov/Pizzeria/releases/download/v2026.12.15/Pizzeria-2026.12.15.war) · [Release notes](https://github.com/Sunagatov/Pizzeria/releases/latest) · [SHA256SUMS](https://github.com/Sunagatov/Pizzeria/releases/download/v2026.12.15/SHA256SUMS)

Deploy the WAR on a Java 8 compatible javax.servlet server. Use a disposable copy of the project’s HSQLDB `testdb` files in the server working directory. The archive contains the application. The database files are in the tagged source.

## 🧾 Follow an order

Create a sample client and a pizza maker, then add an order that links them to a pizza. Change the order in the UI and reopen the list to check the saved values.

The [creation servlet](src/main/java/servlets/AddOrder.java) and [edit servlet](src/main/java/servlets/EditOrder.java) handle the two requests. Compare them with the [order model](src/main/java/models/Order.java) and [JDBC operations](src/main/java/utils/DAO.java) to see where the order fields are stored.

## Features

- Add, edit, list and delete clients and pizza makers.
- Manage orders linking a client, pizza, pizza maker and order dates.
- Persist records in a local, file-backed HSQLDB database.

## Stack

Java · Servlets 3 · JSP · JDBC · HSQLDB · Maven · Jetty

## Run locally

Use JDK 8 and Maven for the original servlet/Jetty toolchain. Run from the repository root
so the relative `testdb` database path resolves beside the supplied database files.

```bash
mvn package
mvn jetty:run
```

Open `http://localhost:8080/web-project/` with the default Jetty context derived
from the WAR name. Check the Jetty startup log if you override that context.

## Project layout

| Location | Contents |
| --- | --- |
| [models](src/main/java/models) | Client, pizza maker, pizza and order models |
| [servlets](src/main/java/servlets) | Create, update and delete handlers |
| [DAO.java](src/main/java/utils/DAO.java) | JDBC persistence |
| [webapp](src/main/webapp) | JSP pages, styles and servlet mappings |
| [pom.xml](pom.xml) | WAR packaging and embedded Jetty configuration |

The database is opened as `jdbc:hsqldb:file:testdb`. Keep its files together when
moving the application; the repository also includes a database archive.
