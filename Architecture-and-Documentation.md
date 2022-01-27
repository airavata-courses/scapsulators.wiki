## The Design

This distributed fault-tolerant system has 8 microservices, and the responsive-UI is intended for desktop browsers, and mobile browsers.

## Frontend UI:

<ol>
<li>Login/Register: React</li>
<li>Homepage with audit history: React</li>
</ol>


## Backend Microservices:

<ol>
<li>API Gateway: NodeJS</li>
<li>Authentication: Java SpringBoot</li>
<li>Audit Save/Fetch: Java SpringBoot</li>
<li>DB Connect: Java SpringBoot with MongoDB</li>
<li>Nexrad Stations Fetch: Python Flask</li>
<li>Weather Report Process: Python Flask</li>
</ol>