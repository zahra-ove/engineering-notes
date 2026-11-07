### what is observability
Understanding system behavior through external signals

### monitoring vs observability
monitoring is a subset of observability

![alt text](image.png)


---
### observability pillars
    - metrics
        used for:
            - high-level overview of system health
            - alerting
            - capacity planning (?????)
    - logs
        discrete records of events
    - traces
        the complete journey of request through the system.\
        the complete story of a request. it has a unique trace ID\
        that follows the request everywhere it goes.\
        there is another concept called `span`: which is\
        a single operation within a trace. each service\
        handling the request creates one or more spans.



![alt text](image-1.png)

### metric
    - counter
    - gauge
    - histogram
        capture distributions of values, providing more insight than just average.



---

### Service Level Indicators (SLI)
An SLI is a carefully selected metric that directly measures a service’s behavior from the user’s perspective.

* SLIs depend on the type of service and who uses it
![alt text](image-2.png)

### Service Level Objectives (SLO)
set specific target values for SLIs \
it's the promise you make about service quality. \
an SLO is a target value for an SLI. \


### Service Level Agreement (SLA)
contractual aggrements with customers \
SLA should always be less than SLO \

---
---

### Prometheus

