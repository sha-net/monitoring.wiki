# **Monitoring metrics, servers and AWS cloudwatch**
### Tools i'm using in this Wiki:

* [Prometheus](https://prometheus.io)

* [Grafana](https://grafana.net)

* [Consul](https://www.consul.io)

How is it working? what do we get at the end of this Wiki?

![Diagram](https://github.com/sha-net/monitoring/blob/master/Monitoring_new_gen.png)

### We will divide the above diagram to 3 main parts:

* The cloud (servers + prometheus server + consul agents)
* Consul server cluster
* Grafana

### In high level:
Each server have its consul agent and register when it start  
The Prometheus server will use auto discover with consul and will get announce on any new server  
The new server will add automatic to the Prometheus server for metrics  
Finally the Grafana datasource will get the data from the prometheus and we can get our graphs/dashboards
