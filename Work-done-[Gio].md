# Work done by Gio-R
13/04/2022
- [general] Request requirements clarification
- [general] Github projects setup

14/04/2022
- [security] Identified main areas on which to focus:
  - development environment (dev-env)
  - produced code (code)
  - repo (repo)
  - build/test/deploy pipeline (pipeline)
  - production environment (prod)
- [security:dev-env] Avoid the commit of secrets using Talisman (prepare config file and instructions for devs to follow)
- [security:repo] set up with Al12rs rules about managing the main branch (done mainly by Al12rs)

15/04/2022
- [security:code,repo] set up dependabot for dependecies updates

16/04/2022
- [security:code] look up tools for static code scan and web app scan. Two proposals have been selected: OWASP ZAP (which type is still up for thought) for the web scan and SonarQube for the static code scan. Both are free and GitHub actions are available. SonarCloud may be a hosted alternative to SonarQube, while CodeQL could be used if the languages used for development are supported.
- [security:code] done an initial test of OWASP ZAP and SonarQube
- [security:pipeline] identified possible GitHub Actions for use of secrets (Vault Secrets, Get Secret Manager secrets)
- [security:pipeline] identified possible tools for container images scanning (Azure tool, GCP tool, Clair, Trivy)
- [security:prod] identified possible tools for logs aggregation (Fluentd, Grafana Loki (good fit with Kubernetes and Prometheus))
- [monitoring] identified possible tool for monitoring (Prometheus)

19/04/2022
- [security:code] test SonarLint -> not usable for Scala, ok for secrets, Java, JS/TS, Python, HTML
- [security:code] decide on use of https://find-sec-bugs.github.io/ for SonarQube, to add rules for Java
- [security:code] found OWASP dependency check, may be an alternative/addition to dependabot 
- [general] requirements integration

20/04/2022
- [security:pipeline] test SAST for Python, Scala and JS on GitHub Actions
- [architecture] draw basic architecture as discussed together

23/04/2022
- [code] start implementing basic web UI
- [security:code] add CodeQL scanning in pipeline

24/04/2022
- [code] implement basic web UI
- [security:code] add Semgrep and FindSecBugs scanning in pipeline
- [code] implement basic Flink job reading from OpenSky API

26/04/2022
- [pipeline] set up basic pipeline with build and deploy to gcp with Enri

27/04/2022
- [security:pipeline] add container scan
- [pipeline] improve pipeline to run only on main for changed services

28/04/2022
- [pipeline, security:code] add pipeline for code analysis to develop
- [security:code] add instructions to run scan locally
- [security:pipeline] start looking to security hardening of workflow
- [pipeline] improve/fix pipeline to run only on main for changed services

29/04/2022
- [pipeline] refactor workflows, fix workflow for pr
- [security:pipeline] look up hardening

30/04/2022
- [security:pipeline] Add ignore-unfixed to Trivy container scan (by using Trivy action instead of Azure)

01/05/2022
- [security:pipeline] Add Dockle scan
- [security:pipeline, security:code] Add Spotbugs check for Maven projects

02/05/2022
- [security:pipeline] fix Java code analysis
- [security] start threat modeling
- [pipeline] look up Terraform, start set up of Terraform (insertion in workflow)

03/05/2022
- [security] threat modeling
- [pipeline] continue trials of Terraform: add pubsub, add list service
- [code] modify aircraft_list to use json string instead of json file as credentials

04/05/2022
- [pipeline] try to deploy Flink on cloud run, found it is no good
- [pipeline, infrastructure] set up kubernetes

05/05/2022
- [pipeline, infrastructure] set up kubernetes
- [pipeline, infrastructure] set up flink on kubernetes (no ha, session mode)

06/05/2022
- [pipeline, infrastructure] set up flink on kubernetes (no ha, application mode), change to cluster nodes for memory requirements reasons

07/05/2022
- [pipeline, infrastructure] refine flink on kubernetes config
- [pipeline, infrastructure] add all services developed till now to terraform config
- [pipeline] make terraform apply run always in workflow
- [security:infrastructure] check tf state encryption (being on Google Storage, it is automatically basically encrypted)

08/05/2022
- [infrastructure] look at monitoring and logging
- [monitoring] start creating monitoring dashboards

09/05/2022
- [monitoring] create monitoring dashboards

10/05/2022
- [monitoring] explore Gatling as load test tool, define some load tests with it
- help Enri with debugging api gateway

11/05/2022
- [code] refactor basic UI, create web server in Go
- [security] improve threat modeling

12/05/2022
- [code] complete basic UI (requires testing)
- [code] update vulnerable go dependencies

13/05/2022
- [code, pipeline, infrastructure] change how authentication of the services works
- [code] correct websocket in ui

14/05/2022
- [infrastructure] try to fix permissions for kubernetes services

15/05/2022
- [infrastructure] try to fix permissions for kubernetes services, noticed errors in flink application 

16/05/2022
- [infrastructure] help Enri with api gateway terraform definition
- [infrastructure] add position service

17/05/2022
- [infrastructure] add ui service, general testing

18/05/2022
- [infrastructure] fix node assignment based on memory on kubernetes

19/05/2022
- [infrastructure] testing to find why flink wasn't working

20/05/2022
- [infrastructure] found out google was removing my automatic role assignment for datastore access, fixed that by manually setting roles

21/05/2022
- [infrastructure] api gateway feature merge
- [security] threat modeling

22/05/2022
- [infrastructure] system testing, fix websocket because of API Gateway lack of support, add log roles
- [security] threat modeling

24/05/2022
- [infrastructure] tests, 
- [infrastructue, pipeline] substitute latest tag with last change commit hash

25/05/2022
- [pipeline] substitute latest tag with last change commit hash

Future plans:
- [security:documentation] threat modeling and risk analysis
- [security:code] do more in depth tests of OWASP ZAP and SonarQube (test Maven scanner with Scala)
- set up pipeline
- set up accounts for each service
- choose tools from identified ones
- [security:code] prepare list of good coding security practices
- [code] look up for Flink high availability -> states_source is a single point of failure
- [code] make used bounding boxes configurable (read from file when starting?), to make the service extendable to other nations
