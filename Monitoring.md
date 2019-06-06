
## Introduction
SiGa webapp provide an endpoint for external monitoring tools to periodically check the generic service health status.
The url for accessing JSON formatted health information with HTTP GET is `/actuator/health`.

Sample request:
`GET https://<server url>/actuator/health`

### Enabling and disabling the monitoring endpoint

This endpoint is enabled by default

To see more detailed data, use the following configuration parameter: 
`management.endpoint.health.show-details=ALWAYS`

To disable the endpoint, use the following configuration parameter: 
`management.endpoint.health.enabled=false`

To disable default spring boot health details, use the following configuration parameter: 
`management.health.defaults.enabled=false`

To enable database health details, use the following configuration parameter:
`management.health.db.enabled=true`

### The response
As a application response, a JSON object is returned with the following information:

| **Field** | **Description** | 
|------------|---------|
| status | General status of the webapp.|
| details.*.status | Status of a specific part of the application.|
| details.*.details | Details of the health of a specific part of the application.|


#### Sample response: 

```{
    "details": {
        "db": {
            "details": {
                "database": "H2",
                "hello": 1
            },
            "status": "UP"
        },
        "siga": {
            "details": {
                "ignite": {
                    "details": {
                        "igniteActiveContainers": 0
                    },
                    "status": "UNKNOWN"
                }
            },
            "status": "UNKNOWN"
        }
    },
    "status": "UP"
}```
