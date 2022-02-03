## The Design

This distributed fault-tolerant system has 8 microservices, and the responsive-UI is intended for desktop browsers, and mobile browsers.

![Project-1 Design](https://github.com/airavata-courses/scapsulators/blob/development-radarstations-feature/Documentation/Microservices-Overview/Project-1.png)

## Frontend UI:

<ol>
<li>Login/Register: React</li>
<li>Homepage with audit history: React</li>
</ol>


## Backend Microservices:

> Add hyperlinks to individual README.md files of microservices.

<ol>
<li>API Gateway: NodeJS</li>
<li>Authentication: Java SpringBoot</li>
<li>Audit Save/Fetch: Java SpringBoot</li>
<li>DB Connect: Java SpringBoot with MongoDB</li>
<li><a href="https://github.com/airavata-courses/scapsulators/blob/development-radarstations-feature/README.md">Nexrad Stations Fetch</a>: Python Flask</li>
<li><a href="https://github.com/airavata-courses/scapsulators/blob/development-reportweather-feature/README.md">Weather Report Process:</a> Python Flask</li>
</ol>