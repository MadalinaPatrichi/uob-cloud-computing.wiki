# Notes from UoB cloud meeting

7/8/18 - Daniel Shien (UoB), Matthew Gilliard, Nisha Lad, Martin Hogg (Oracle)

## Goals:

Tutorials to help students get started with Cloud Computing, OCI
Help to make it easier for students to use Cloud resources after graduating
Students can use and understand concepts of IaaS
A Guided Example so that they will find it easier to learn

## Lecture slots:

5x 50m lecture slots.
In weeks 1-5 or 2-6 of next semester (ie starting early October)
Oracle lectures to be on Thurs focussing on examples, demos, walkthroughs. These follow a Monday lecture talking about cloud tech in the abstract, so Thurs lectures shouldn't need too much explanation.

## Material:

5 Lectures:
  - Overview of ToDo app architecture
  - VMs
  - Docker/Containers
  - Kubernetes
  - Metrics: liveness/readiness checks, monitoring, autoscaling

We should provide standalone tutorials so that:
  - UoB can test the scripts beforehand
  - Students can follow the tutorials outside the lectures
  - The tutorials can be used as a base for future courses
  - The tutorials can be used outside of the context of this lecture course (ie Open-Sourced)

Possible extensions:
  - Failure Injection, testing distributed apps
  - Security
  - Multitenancy
  - Canarying & other upgrade strategies
  
Possible coursework (50h, groups of 3): build a K8s auto-scaler based off 

## Stuff we need to make:

ToDo app composed of:
  - Single-Page JavaScript app
  - Spring Boot API
  - MySQL for persistence
  - (once cloud-hosted) Auth handled with "Login with Google"
  - (once cloud-hosted) Use Object Storage for pictures uploaded to ToDo App.

Standalone tutorials following the structure of the 5 lectures above.
Tutorials should be split between any-cloud generic instructions ("you will need a VM to run this") and OCI-specifics ("Here's how to create a VM on OCI").

Git history and tags should be very clean to allow students to follow as the project evolves.

This should be ready for some review by mid-september.

## Student Groups:

  - ~90 Cloud Computing MSc students: Will be attending the lectures and doing the coursework
  - 2nd year Software Engineering students: May be able to reuse the Spring Boot app for their OO course