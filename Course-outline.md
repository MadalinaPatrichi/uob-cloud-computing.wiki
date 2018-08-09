This applies to lectures and written notes:

## Week 1 - Overview of the App (Running locally)

  Benefits? Understanding of the app architecture
  
  OCI: None

  - Single-Page JavaScript app
  - Spring Boot API
  - MySQL for persistence
  - Image attatchements written to disk
  - CI pipeline builds a Jar

## Week 2 VMs

  Benefits?  Publicly-accessible. Scriptable/checkpoint/backups. Consistent OS.

  OCI:  Cloud instances. Shapes. Security Groups & security lists

  - Creating an OCI VM
  - SSHing to it
  - Installing prereqs
  - Installing MySQL, Java, the app, etc
  - DNS name from dynamic DNS service (OCI one?)
  - Images change from stored on disk to using OOS
  - Auth via "Login with Google"
  - (option of running on multiple VMs)

## Week 3 Docker & Containers

  Benefits?  Easy deployment.  Local dev & deployment environment are the same (ie Linux+containers).

  OCI: OCIR (Image Registry)

  - Containerize (MySQL), Java App, (Nginx)
  - CI pipeline is building docker images
  - Deploy them to OCI registry
  - Install 3 containers to a (new) VM

Question: Do we need to talk about container security here?
Question: Do we need to talk about load-balancers this week? or at all?

## Week 4 K8s (OKE!)

  Benefits? Single place to define multi-container apps.  Upgrade/rollback.  R/G deployment of new versions.

  OCI: OKE.  MySQL Operator

  - Create an OKE cluster
  - K8s manifest for deploying the 3 containers:
    - 3x API servers. 2x Nginx
  - Deploy. Upgrade something
  - MySQL operator

## Week 5 Metrics, monitoring for observability - and also metrics for autoscaling

  Benefits?

  OCI:
  
  - Client-side load generator
  - Prometheus + Grafana
  - Autoscaling - based on what?
    - What does K8s do out of the box for scaling (CPU?)
    - Custom metric scaling (customer-facing metric)

