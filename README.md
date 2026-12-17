# Service Twin: Open-source telemetry-driven modeling, simulation and optimization of microservices

Service Twin is an open-source tool for telemetry-driven modeling, simulation and optimization of microservice systems.

It can process OpenTelemetry data to build the stochastic model of a microservice system, and has a simulation framework to run extensive analysis on the behaviour of the system. Data can be loaded with provided storage connectors ([Prometheus](https://prometheus.io/) and [Jaeger](https://www.jaegertracing.io/)) and the connector interface for additional sources.

## Project Summary
Nowadays, numerous modern applications follow the microservices architecture. However, the dependencies between the components cause unique failure modes, e.g. cascading overloads, retry storms, timeout amplifications or metastable failures. The operators have telemetry tools to monitor the application, but this information is often insufficient to understand the bottlenecks and limitations. Our goal is to build an open-source simulation toolkit that creates a fitted, stochastic model of a microservice system. It can use observability data (OpenTelemetry data through Prometheus and Jaeger), or during the development phase, the planned system can be described with a configuration file, using a library of template components. 
Once the model is built from template components or exported metrics, the simulator assesses stability and robustness under expected and extreme load profiles and creates a detailed report which can be used for capacity planning and cost estimation.



## Architecture
![Architecture](./svctwin-arch.png)