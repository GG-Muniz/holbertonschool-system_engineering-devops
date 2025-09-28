# Web Infrastructure Design

This directory contains whiteboarded designs and explanations for the web infrastructure tasks.

## Purpose
Design, explain, and document web infrastructure topologies while focusing on:
- What each component is and why it’s used
- Data flow from user to application and database
- Tradeoffs and known issues (SPOF, scaling, maintenance)
- Security and observability enhancements (firewalls, HTTPS, monitoring)

The project is manually reviewed. Screenshots/diagrams are stored locally as PNGs and referenced from answer files per task.

## Files in this directory
- `0-simple_web_stack`:
  - One-server LAMP-like stack using Nginx (web), app server, and MySQL.
  - Diagram: `0-simple_web_stack.png`
  - Includes: roles of server/domain/DNS/web server/app server/DB; HTTP/TCP; issues (SPOF, downtime, no scale).
- `1-distributed_web_infrastructure`:
  - Three-server design with HAProxy + two web/app servers + one DB server.
  - Diagram: `1-distributed_web_infrastructure.png`
  - Includes: LB algorithm (round‑robin), Active‑Active, DB primary/replica concept, remaining SPOF/security/monitoring gaps.
- `2-secured_and_monitored_web_infrastructure`:
  - Secured/monitored three-server design with firewalls, HTTPS, and monitoring agents.
  - Diagram: `2-secured_and_monitored_web_infrastructure.png`
  - Includes: why firewalls/HTTPS/monitoring; QPS monitoring approach; limitations (LB TLS termination, single-writer DB, identical stacks risk).
- `3-scale_up`:
  - Scale-out design splitting tiers and clustering load balancers with a VIP.
  - Diagram: `3-scale_up.png`
  - Includes: why each added element; independent scaling for web/app; DB replication; zero‑downtime notes.

## How to view diagrams
Open each answer file to see the `Diagram:` line or open the PNGs directly in this folder. If submitting externally, you can upload the PNGs to an image host and paste the public links into the answer files.

## Repo/Submission
- Repository: `holbertonschool-system_engineering-devops`
- Directory: `web_infrastructure_design`


