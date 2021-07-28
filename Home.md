## ArieTech Dashlight Microservice Research Area

> Architecture Overview

![Microservice Architecture Overview](https://ariemedia.blob.core.windows.net/common/architecture_overview.png)

The Dashlight Framework is an extensible Microservice Framework build using the *Domain Driven Desgin* pattern. Components are:

**4 Core Domains**
* Data - Materialized data, connected to an underlying source (e.g. external system via odbc bridge)
* Domain - Core services, a Rule-Engine for building specialized presentation of data from other services
* Analytics - Statistics and KI analytics service for [cached] analytics of materialized data 
* Portal - Order-Entry Portal

