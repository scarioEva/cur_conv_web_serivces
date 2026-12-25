# Currency Conversion Web Service (CurConvRS)

A Java REST web service that stores currency exchange rates in a JSON file and serves them to the travel agency application. Originally provided by NTU and extended as part of the Cloud Technologies coursework (MSc Computer Science).

## What it does

- **Currency list:** returns the list of supported currencies and their rates, read directly from `rates.json`.
- **Exchange rates:** converts between currencies using the stored rates.
- **Update rates:** lets you update the rate for a specific currency code, saving the new rate back to the JSON file for future use.
- **Gateway access:** the Node.js Travel Agency REST API calls this service through its `/curConv` endpoints (`getList`, `chgRate`, `exchangeRate`, `setCurrency`, `getSelectedCurrency`), so the web app never talks to it directly.

## Tech stack

Java 8, JAX-RS REST service, Apache Tomcat 8, NetBeans project, Docker, JMeter

## Deployment

The service is packaged as `CurConvRS.war` and runs in a Tomcat 8 Docker container (`tomcat:8.0-alpine`), with `rates.json` and the JMeter test plan copied into the image. It is deployed as its own Azure App Service, alongside the Node.js API, each exposed on port 8080.

## Load testing

JMeter test plans are included (`jmeterCurConvRS.jmx` and the stress-test variants in `CurConvRS/`), covering the service's endpoints under concurrent load.

## Getting started

1. Clone the repository.
2. Build the project in NetBeans (or with Ant using `build.xml`) to produce `CurConvRS.war`.
3. Build the Docker image with `docker build -t curconv .` and run it with `docker run -p 8080:8080 curconv`, or deploy the WAR to any Tomcat 8 server with `rates.json` alongside it.

## Related repositories

- [travel-agency-rest-api](https://github.com/scarioEva/travel-agency-rest-api) — the Node.js/Express API that calls this service
- [travel-agency-web-app](https://github.com/scarioEva/travel-agency-web-app) — the React front-end

## Copyright and Licence

Copyright (c) 2024 Akhil Ashokan. All rights reserved. Shared for
portfolio viewing only. No copying, reuse, redistribution, or submission
as coursework without written permission. See the [LICENSE](LICENSE) file.
