# Worldpay ews-simulator 

## What is the simulator?
The simulator provides a simulation of the production environment. Requests should be sent to this simulator in the exact same way as you'd to EWS or production environment. The simulator validates the request format and approves it if, it matches the EWS API requirements. The simulator is developed in Spring boot and the jar has a self contained Apache Tomcat v8. 

The simulator only supports EWS requests of latest API v4.3.0. It does not maintain any state, but has logic built in to provide predictive results on most of the responses.

 

## Features
* _**Soap header validation**_
The soap header validation can be turned on by passing `-Dvalidate-header=true` argument while starting the simulator. This enables validation on all requests sent to the simulator.
* _**merchant-ref-id**_ Optional field that is responded back on the response. This field is used for simulating delay and error responses.
* _**correlation_id**_ Same value is present in the response, if present in the request, else a random value is placed.
* _**Payment method**_ Is determined by modulo-4 of the last digit of registration id. Map of values are in the table below.
* _**ECI(Electronic Commerce Indicator)**_ In the response, ECI is based on the payment method of the request as shown in the table below

| Last digit of registration_id % 4 | Payment Method | ECI |
|-----------------------------------|----------------|-----|
| 1 | ANDROID        | 01  |
| 2 | APPLE          | 02  |
| 3 | SAMSUNG        | 03  |

