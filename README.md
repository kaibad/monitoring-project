![Project Architecture](./images/architecture.png)

# What iam going to do in this project

1.  Launch EC2 — right instance type, security groups, key pair
2.  Install Docker on the EC2
3.  Run Pokemon App via Docker
4.  Add Monitoring Stack — Prometheus + Node Exporter + Alert manager
5.  Set up Grafana dashboards
6.  Configure Gmail alerts — site down, CPU high, memory overflow

## phase 1 ( Running application)

- launch and ec2 instance (server)
- ssh into the instance and then install docker
- create a docker-compose.yml and write configuration with the image name kailashbadu/pokemon-app:v1.1.1
- docker compose up -d
- copy the public ipv4 address of instance. adn open in browser
- fix: add 80 port number to the inbound rule of the security group

## phase 2 (Install prometheus and grafana)

- create a new instance (monitoring tools)
- ssh into it
- install docker first (if using docker fro prometheus)
- i used traditional way to install using wget
- extract it with tar
- Install back box exporter
- install alert manager
- install node exporter in first instance (server)
- cd node_exporter
- ./node_exporter & (to run in background)
- the node exporter runs on port 9100 ad it in server's security group's inbound rule
- access it using <public_ip>:9100
- click metrics to see all metrics

## phase 3

### set up prometheus

- ssh into monitoring tools server
- run prometheus
- ./prometheus &
- add the 9090 port to security group
- status go to target
- we can see active http:/localhost:9090/metrics running
- as of now there is no rules
- vim alert.rules.yml
- edit prometheus.yml, add rule in the prometheus.yml which is the default configuration of prometheus
- restart the prometheus , pgrep prometheus then kill 2913

### set up alert manager

- cd alertmanager
- cat alertmanager.yml this file is to cconfigure the email addres we want to receive notification
- before runnig the alert manager we have to create create alert rules in prometheus
- after adding rule to prometheus.yml the start the alert manager
- ./alertmanager &
- add port 9093 in inboud rules
- open in browser publicip:9093

## phase 4

- now go to prometheus and edit premetheus.yml and set alertmanager with its ip (where alert manager is set):port
- next we need to set the node exporter and blackbox exporter to prometheus to enable prometheus to scrape those metrics
- edit the prometheus.yml scrape_configs:
  ```bash
  - job_name: "node-exporter"
   static_configs:
     - targets: ["${EC2_APP_IP}:9100"]
  ```
- restart the prometheus , pgrep prometheus then kill 2913
- check if the node expoter is added to prometheus or not by goin to target > node-exporter
- now we need to add the balckbox exporter add the blackbox exporter job to scrape_configs:

```bash
 - job_name: "blackbox"
    metrics_path: /probe
    params:
      module: [http_2xx]
    static_configs:
      - targets:
          - "http://32.192.40.51:80"
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: localhost:9115
```

- restart the prometheus , pgrep prometheus then kill 2913
- check if the node expoter is added to prometheus or not by goin to target > blackboc
- blackbox is added but we can see there the state is downing down.Apllication is runnig but still it is showing down state because. we have not started blackbox exporter
- cd cd blackbox_exporter
- ./blackbox_exporter &
- the balack box exporter is runnig in port 9115 so add it to security group and access it in bworser

## Phase 5 (now we need to setup alert manager)

- cd alertmanager
- edit alertmanager.yml

```yml
global:
  resolve_timeout: 5m
  smtp_smarthost: "smtp.gmail.com:587"
  smtp_from: "kailashbaduatwork@gmail.com"
  smtp_auth_username: "kailashbaduatwork@gmail.com"
  smtp_auth_password: "agga vava babab ababab" # this is fake app pass enter yours
  smtp_require_tls: true

route:
  group_by: ["alertname"]
  group_wait: 10s
  group_interval: 5m
  repeat_interval: 1h
  receiver: "gmail-alerts"

receivers:
  - name: "gmail-alerts"
    email_configs:
      - to: "kailashbaduatwork@gmail.com"
        send_resolved: true

inhibit_rules:
  - source_match:
      severity: "critical"
    target_match:
      severity: "warning"
    equal: ["alertname", "instance"]
```

- for app passowrd https://myaccount.google.com/u/1/apppasswords
- before that 2fa is turned on
- restrt the alertmanger
- restart the prometheus
- go to prometheus dahsboard
- refresh
- alerts tabs > we can see there diffrennt alerts siteDwon, INstance Down etc

## phase 6(testing)

- test the siteDown
- ssh into deployement server
- docker compose down
- the site is down
- after 1m of the site down the trigger enter to firing state and we should be receiving notification on email
- the mail comes with firing
- i understand every service have the node exporter and the node exporter is runnig continuolsy until the applcaition is down . once the aplication is down the node exporter goes down ..and then the prometheus will know about the virtual machine is down
- prgep node_exporter
- kill 2486
- the node exporter is down
-

# Output Screenshots

[Proof of Work (ScreenShots)](./Output.md)
