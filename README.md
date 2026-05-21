# What iam going to do in this project

1.  Launch EC2 — right instance type, security groups, key pair
2.  Install Docker on the EC2
3.  Run Pokemon App via Docker
4.  Add Monitoring Stack — Prometheus + Node Exporter + Alertmanager
5.  Set up Grafana dashboards
6.  Configure Gmail alerts — site down, CPU high, memory overflow

## phase 1 ( Runninh applciation)

- launch and ec2 instance (server)
- ssh into the instance and then install docker
- create a docker-compose.yml and write configuration with the image name kailashbadu/pokemon-app:v1.1.1 
- docker compose up -d
- copy the public ipv4 address of insatnce. adn open in browser
- fix: add 80 port number to the inbound rule of the securoty group


## phase 2  (Install promethues and graphane)

- create a new instance (monitoring tools)
- ssh into it
- install docker first (if using docker fro prometheus)
- i used traditional way to install using wget
- extract it with tar
- Install back box exporter
- insrall alert manager
- install node exporter in fisrt instance (server)
- cd node_exporter
- ./node_exporter & (to run in background)
- the node exporter runs on port 9100 ad it in server's security group's inbound rule
- acces it usinf <pulic_ip>:9100 
- click metrics to see all metrics

## phase 3

### set up promethues
- ssh into monitoring tools server
- run promethues
- ./prometheus &
- add the 9090 port to security group 
- status go to target
- we can see active http:/localhost:9090/metrics running
- as of now there is no rules
- vim alert.rules.yml
- edit prometheus.yml, add rule in the prometheus.yml which is the default configuration of promethues
- restart the prometheus , pgrep prometheus then kill 2913


### set up alert manager

- cd alertmanager
- cat alertmanager.ymlm this file is to cconfigure the email addres we want to receive notification
- before runnig the alert manager we have to create create alert rules in prometheus
- after adding rule to prometheus.yml the start the alert manager
- ./alertmanager &
- add port 9093 in inboud rules
- open in browser publicip:9093



## phase 4
