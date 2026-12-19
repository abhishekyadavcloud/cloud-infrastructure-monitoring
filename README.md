# Cloud Infrastructure Monitoring

I built this project to learn how infrastructure monitoring works in a real server environment.

I am using two Ubuntu servers on Oracle Cloud's free tier. One server hosts my websites and applications, while the other is dedicated to monitoring.

## Tools Used

- Oracle Cloud Infrastructure
- Ubuntu Linux
- Prometheus
- Grafana
- Node Exporter
- Nginx
- Let's Encrypt
- Certbot
- Cockpit

## My Server Setup

### Server 1 - Application Server

- Hosts my websites and web applications.
- Handles application workloads.
- Runs Node Exporter to expose system metrics.

### Server 2 - Monitoring Server

- Runs Prometheus and Grafana.
- Collects metrics from both servers.
- Uses Nginx as a reverse proxy.
- Provides secure access to Grafana over HTTPS.

## Architecture

```text
Application Server       Monitoring Server
  (Node Exporter)         (Node Exporter)
         |                       |
         +-----------+-----------+
                     |
                 Prometheus
                     |
                   Grafana
                     |
              Nginx + HTTPS
                     |
                 Web Browser
```

## What I Can Monitor

- CPU usage
- Memory usage
- Disk usage
- Network traffic
- System load
- Server uptime

I can switch between both servers directly from the Grafana dashboard.

## Secure Access

I configured Nginx as a reverse proxy for Grafana and enabled HTTPS using Let's Encrypt.

I also configured automatic certificate renewal and successfully tested it using Certbot's dry-run feature.

## Performance Testing

To test the monitoring setup, I sent a long prompt to an AI-powered web application running on my application server.

I monitored CPU usage using both Cockpit and Grafana.

During the test:

- Cockpit showed around 25% CPU usage.
- Grafana initially showed around 15%.
- Grafana gradually reached around 22%.

Both tools detected the increase in CPU usage, but Grafana responded more gradually.

This helped me understand how different sampling and averaging intervals can affect monitoring results. I still need to verify the exact intervals.

## What I Learned

While working on this project, I learned how to:

- Monitor multiple Linux servers from a single dashboard.
- Collect system metrics using Prometheus and Node Exporter.
- Configure Grafana dashboards.
- Set up an Nginx reverse proxy.
- Configure HTTPS and test certificate renewal.
- Observe server performance during an actual application workload.

## Project Progress

- [x] Linux server setup
- [x] Node Exporter setup
- [x] Prometheus setup
- [x] Grafana configuration
- [x] Monitoring both servers
- [x] Nginx reverse proxy
- [x] HTTPS configuration
- [x] Certificate renewal testing
- [x] Live performance testing
- [ ] Automatic alerting
- [ ] Email notifications
- [ ] Troubleshooting documentation
- [ ] Incident response testing
- [ ] Screenshots and configuration files
      
## Grafana Workload Test

Before workload - CPU 2.7%, RAM 56%.
![Before workload](01-before-workload.png)

During workload - CPU 11.7%, RAM 60.1%.
![During workload](02-during-workload.png)

Increased workload - CPU 13%, RAM 60.1%.
![Increased workload](03-increased-workload.png)

Final workload - CPU 14.3%, RAM 60.2%.
![Final workload](04-final-workload.png)

Result - CPU increased from 2.7% to 14.3%, while RAM stayed around 56% to 60%.

## What's Next?

My next goal is to configure automatic alerts for high CPU usage, memory usage, disk usage, and server downtime.

I also plan to document real troubleshooting scenarios, including the commands used to identify and resolve server performance issues.

I will continue updating this repository as I work on these improvements.

## Author

Abhishek Yadav
