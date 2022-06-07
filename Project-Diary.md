# Project Diary
This document is a recording of the work and decisions taken during the development of the project.

Not everything was recorded due to simply there being too many things and some group members used it more than others, but it should still offer a good timeline overview of all the progress and work done on the project.

Online version: https://github.com/SRS-Group-2/airspace-monitoring/wiki/Project-Diary

# 11th April
### General:
- Finalized group participants.
- Agreed to use Telegram for discussing.
- Agreed on assigned Airspace monitoring project.
- Agreed on weekly in person meetings in Bologna.
- Created a Team on Teams and scheduled a Teams meeting for the next day.

# 12th April
### General:
- Team meeting:
    - Discussed merits of GCP and Azure.
    - Agreed on GitHub for code hosting.
    - Agreed on GitHub Projects for task management.
    - Agreed on GitHub Wiki for documentation.
    - Discussed individual experience, skills and knowledge better allocate tasks.
    - Discussed requirements and found questions to ask client (tutor).
    - Tentatively decided on Scala for backend.
    - Assigned tentative roles:
        - GrikFreak, nicobari: development
        - Gio-R: security
        - Al, enri: operations
    - Assigned tasks and fixed a teams meeting for 21/04 (enri will be away for a week).
    - Decided on English for all project related documents.
### Al:
- Set up a GitHub organization for the team.
- Set up a GitHub repo for the project.
- Set up wiki pages.
- Set up GitHub permissions and invites.
- Started studying Docker basics.
### Gio-R:
- Sent email to client for requirements clarification with enri and nicobari.
- Set up GitHub Projects boards with Al.
### Grik & nicobari:
- Set up meeting for 14/04 to study OpenSky API and investigate other APIs.

# 13th April
### General:
- Got answer from client regarding requirement doubts.
- Discussed requirements on Telegram.
- Discussed API language choice, considered JS for API and Scala for computation behind the scenes.
- Discussed front end briefly.
### Gio-R:
- Set up useful links wiki page.
- Created Requirements wiki page and elaborated them some.
### Al:
- Investigated Scala frameworks and tools for creating an API: many tools, some too big, some too limited for our purposes. No standout solution.
- Continued learning and familiarizing with Docker.

# 14th April
### General:
- Discussed secret scanning solutions for secret commit prevention.
- Found that GitHub automatically scans for secrets on public repos.
- Discussed requirements again and found uncertainties concerning:
    - Historical data granularity.
    - Route display requirements. 
### Al:
- Set up push prevention rules for main branch with Gio-R.
- Tested Talisman setup and found that it isn't infallible but should prevent most common problems.
- Reformulated the explicit requirements in a more concise an schematic manner.
- Finished learning and familiarizing with Docker.
- Wrote instructions for the rest of the team to install WSL2 and Docker desktop.
### Gio-R:
- Sent mail to professor to communicate interest in project workspaces on uni premises.
- Investigated pre-commit secret scanning, selected Talisman as solution.
- Wrote instructions for the rest of the team to install Talisman.
- Set up Dependabot on GitHub for dependency update management.

# 15th April
### Al:
- Added "need clarification" section to Requirements document.
- Participated in API investigation meeting, mostly as listener.
- Investigated GitHub actions as a CI solution: completely free, feature rich, supports containers and best integration with GitHub. Limits well beyond what we require.
- Investigated GitHub Workspaces for collaborative development but found no free option.
- Started investigating devcontainers for instant, portable and isolated development environment setup.
### nico & Grik:
- Meeting for API investigation:
    - Investigated what data OpenSky offers, comparing with what the requirements want.
    - Investigated other APIs to obtain aircraft model from ICAO24 identifier: selected OpenSky database as optimal solution.
    - Investigated other APIs to obtain number of passengers or even number of seats:
        - Most other APIs in airtraffic domain are payed subscription based.
        - Most free offers are incredibly limited (100 requests/month).
        - No suitable solution was found.
    - Investigated solution for CO2 emission estimation:
        - Most calculators require number of passengers and other characteristics  like fuel load as well as aircraft model.
        - Found useful resources to approximate emissions ourselves:
            - https://www.eci.ox.ac.uk/research/energy/downloads/jardine09-carboninflights.pdf
            - https://en.wikipedia.org/wiki/Fuel_economy_in_aircraft
        - We are still missing a database for model -> emissions
- Wrote detailed table for OpenSky API and OpenSky database.
- Wrote concise schema (abstract) for interesting API endpoints.

# 16th April
### Al:
- Investigated solutions for work logging:
    - There are apparently no solutions for shared work diaries, could be an idea for future projects.
- Manually created a document with dated sections where team can log work and progress done (Project Diary).
- Filled in Project Diary with all previous done work that was recalled.
- Investigated markdown collaboration tools for simultaneously editing documentation: found HackMD, but everyone with link can edit as well.
- Rewrote a more concise version of the openSky API reference.
- Investigated OpenSky aircraft database:
    - There is no official API to query it.
    - There is actually an API metadata/aircrafts but there might be a origin check.
    - We may need to download the dataset and make our service.
- Found atmdata page which is a reference to get all kinds of air traffic related data.
- Started investigating some pages on there.
- Found some similar projects to ours, which could be useful as reference.
### Gio-R:
- look up tools for static code scan and web app scan. Two proposals have been selected: OWASP ZAP (which type is still up for thought) for the web scan and SonarQube for the static code scan. Both are free and GitHub actions are available. SonarCloud may be a hosted alternative to SonarQube, while CodeQL could be used if the languages used for development are supported.
- done an initial test of OWASP ZAP and SonarQube
- identified possible GitHub Actions for use of secrets (Vault Secrets, Get Secret Manager secrets)
- identified possible tools for container images scanning (Azure tool, GCP tool, Clair, Trivy)
- identified possible tools for logs aggregation (Fluentd, Grafana Loki (good fit with Kubernetes and Prometheus))
- identified possible tool for monitoring (Prometheus)

# 18th April
### Al:
- Wrote email to ask client for requirement clarifications and potential future meeting hours, with Gio-R's help.

# 19th April
### General:
- Teams meeting with Gio-R, Al, nico, Grik:
    - Identified implicit API requirements.
    - Defined draft of API public endpoints.
    - Discussed about cloud vendor lock in (would be better if service could be migrated without too much effort).
    - Discussed about database choices (decided to investigate -> nico, enri).
    - Defined for each API endpoint what the basic approach will be to satisfy the service.
    - Discussed potential scalability issues for each end point and for websockets.
    - Decided to look into best approaches for scalable real-time data streaming (Al).
    - Assigned Gio-R to look into spin up services approaches for long service requests (polling and streaming data).

# 20th April
### Gio-R
- test SAST for Python, Scala and JS on GitHub Actions
   - FindSecBugs for Java and Scala is really rich
   - bandit works well for Python
   - CodeQL is inferior to the language specific tools
- draw basic architecture as discussed together

# 21st April
### General:
- Teams meeting to discuss backend architecture:
    - Analyzed for each service if it can be isolated from the rest.
    - Aircraft info can be completely standalone, downloading and hosting the database ourselves seems like a better option (~90 MB). Since no writing happens it can safely be replicated as much as needed.
    - For distance and co2 (and history) we need to poll states/all each 15-30 secs, and create 5 min increments of distances/emissions.
    - Aircraft list could be implemented in two ways:
        - Simply forward request to states/all and compute list of active aircraft from the response.
        - Keep an up to date list of active aircraft from the existing stream of states/event we already monitor for distance and co2.
        - Second option has less delay and doesn't add more requests to Opensky, but is always on, even with 0 clients.
    - Single aircraft position can take from the stream of events made for co2 and distance.
    - History endpoint is simply the 1h/6h/24h endpoint saving values each hour.
    - Found out that all flights opensky endpoints contain stale data (calculated in batch at the end of the day), so they are not fit for real-time data.
    - Sent email to tutor to ask how to proceed.
    - Tutor answered that we can remove the requirements about takeoff and landing.
    - Assigned work to do for each person.

# 22nd April
### General:
- Teams meeting with tutor (Al, enri, nico):
    - Tutor retracted requirements about landings and takeoff events.
    - For Italian bounding box, the general bounding box suffices.
    - For CO2 it would be nice to make a statistic about most frequent aircraft model, and use that for CO2 estimation.
    - Otherwise best effort for CO2 is ok
    - If we can we should try to see if we can expose the stream to the public, if it can be done in a secure way. Fall back to websocket otherwise. Websocket for browser anyways.
    - Tutor liked more splitting events for each airplane, but we should see which version is better.
    - Workload: 
        - Scalability should be mostly theoretic considering the constraints of our free resources.
        - We create our software, then analyze the limits and find what would be the best way to improve scalability after that.
        - Some numbers to go from:
            - Around 1000 clients, a few hundreds concurrent (300-400).
            - For sure less than 100 000 peak.
    - Reliability:
        - Same concept, work best effort, mostly consider theoretically where to replicate and which could be the week links and single point of failure.
    - No particular suggestion for PUB/SUB vs Streaming.
    - No particular suggestion for database, but mysql and postgres should work fine.
    - For list of current active flight a single request should be fine, no need to create a stream here.
### Al, enri, Nico:
- Looked into how to create api server in scala, tried a tutorial.
### enri, nico:
- Looked for main differences between Azure Cloud Service and Google Cloud Platform:
    - Found out that the former is cheapier in terms of general pricing, but it gives less services in the free plan.
    - Found out that Google Cloud Platform provides in the free plan all is needed to build the system and that might not be necessary to use extra credits.
    - Analyzed GCP pricing.

# 23rd April
### Al, Grik:
- Investigated scala frameworks for rest API.
- Tried using AKKA HTTP, but found it very difficult to understand for people who are not familiar with scala actors already.
- Looked at other options:
    - Nodejs slowest, scala ok, go faster, rust op.
    - Rust not really mature (missing libraries and support), harder to code.
    - Go easy, fast, but has pointers (yikes)
- Tried implementing a Rest API server in GO with Gin framework. 
    - Extremely simple and short code, easy to understand. Fast to implement. 
    - Go tooling looks easy and solid: `go get .` `go run .`
- Looked into mySQL as database for aircraft info:
    - Best solution seems to be to directly learn to use the docker container with the database.
    - Need to learn how to store persistent data on Google Cloud.
### Gio-R
- start implementing basic web UI
- add CodeQL scanning in pipeline 
   - it's really basic, but it shows the most important errors

# 24th April
### General:
- Decided to use Google Could Platform:
    - More free-tier offerings than azure.
    - Good GO language integration.
    - Lots of tutorials and rich documentation.
### Gio-R
- implement basic web UI (node, express)
- add Semgrep scanning in pipeline, with various security rules and rules for JS
   - Semgrep is used by Gitlab in their CI, it seems to work well for JS
### Al
- Added dev container configuration for basic web ui.

# 25th April
### General:
- Teams meeting with everyone:
    - Locked google as the cloud platform.
    - Decided to use Flink for the backend (tutor taught us how to use it and has all the features we need)
    - Very likely to use Google PUB/SUB service for messages as it's provided by google, has good free plan, and has integration for almost any language.
    - Very likely to use golang with gin for REST API servers.
        - most of us are familiar with the language
        - very easy to use and read
        - good performance and easy API framework with gin
    - Need to investigate go -> pub/sub integration
    - Need to investigate go -> websocket integration
    - Need to investigate how to actually deploy containers and APIs on google cloud.
    - Al and Grik will start implementing the API enpoints in GO.
    - Nico will start working to set up the flink source from the opensky API (Gio-R already started).
    - Gio-R and enri will investigate deployment and pipeline setup for google cloud.
### Al, Grik:
- Finished implementing aircraft/info enpoint in go:
    - Created sqlite database from the CSV file.
    - Created enpoint `aircraft/<icao24>/info`
    - Checked input value if it is 6char icao24.
    - Queried db for info.
    - Returned info in json format:
        - icao24
        - manufacturername
        - model
        - registration
        - serialnumber
    - Return 406 invalid parameter if passed icao24 isn't 6 characters long.
    - Return 404 not found if database query didn't find the icao24.
### Gio-R
- [code] implement basic web UI
- [security:code] add Semgrep and FindSecBugs scanning in pipeline
- [code] implement basic Flink job reading from OpenSky API

# 26th April
### nico & enri:
- Unified source message in flink component.
- Looked for more information about how to link Flink with Google Pub/Sub:
    - Found out that it is possibile to use PubSubSink, already implemented in Flink.
    - Need to define a way of serialize data that are sent to Pub/Sub, in particular the choice is between JSON and AVRO.
### Al, Grik:
- Created multistage dockerfile for production aircraft/info service container (~90Mb with embedded database)
- Looked into alpine vs distroless vs scratch:
    - Alpine is a distro, but uses muslibc as c std library, which reportedly can be much slower than libc.
    - Distroless and scratch are basically the same distroless have some very basic things like certs.
    - Distroless are like 1Mb bigger than scratch if at all.
    - We ended up using distroless for go since it can be compiled in native (no jvm or runtime needed).
- Made port and release mode settable from environment.
- Created devcontainer for other developers to use.
- Started looking into bigquery usage from go.
- Decided to tackle co2 and distance history enpoint service the next day.
### Gio-R, enri
- [pipeline] set up basic pipeline with build and deploy to gcp

# 27th April
### General:
- Discussed repo configuration: 
    - One develop branch, one production branch.
    - Some temporary feature branches.
    - Each service in its folder under backend/service-name
- Found how to make talisman ignore go.sum file (scopeconfig: - scope: go)
### Al, Grik:
- Investigated how to use google bigquery service.
- Created dataset and table with test values.
- Implemented go application to calculate the sum of the distance/co2 from values in the table.
- Problem: On very low workload (sum of 3 values) response time was 2.15 seconds. 
- Way too slow for what it needs to do. 
- Bigquery might not be ideal for fast responses, more for slow massive data queries. 
- Decided to try Cloud mySQL offered by google:
    - Google hosted container running mysql server, everything managed by them.
    - Have to learn how to put data in and how to interact wit it form other containers or from local.
### nico & enri:
- Added json serializer.n
- Investigated how to use pubsub as a sink for the flink pipeline.
- Investigated and installed pubsub emulator on local machine for testing.
- Made some trials with google pubsub emulator.
### Gio-R
- [security:pipeline] add container scan
- [pipeline] improve pipeline to run only on main for changed services

# 28th April
### Al:
- Added talisman (precommit hook check) exclusions for go and node common files (go.sum)
- Rebuilt aircraft_info database to exclude from the table all superfluous data. 
- aircraft/info production image is now ~50Mb down from ~100Mb.
- Added instructions on how to generate the database.
- Improved a couple of things in the dockerfile and response json.
- Merged feature/aircraft_info into develop branch.
- Updated go dependencies to try to mitigate a vulnerability (crypto).
- Changed distroless image to try to mitigate glibc vulnerability.
### Al, Grik:
- Started implementing distance/co2 history endpoint in go with bigquery as temp database.
- Bigquery was uncooperative both for authentication and returned value format.
- Decided to look into setting up a mySQL db on google's cloud SQL service.
- Pushed work done so far.
### nico:
- Managed to link the flink pipeline to the pubsub emulator.
- Managed to receive states messages from the source through the pubsub emulator.
- The flink pipeline now only need to be adapted to the real google cloud.
### Gio-R
- [pipeline, security:code] add pipeline for code analysis to develop
- [security:code] add instructions to run scan locally
- [security:pipeline] start looking to security hardening of workflow
- [pipeline] improve/fix pipeline to run only on main for changed services

# 29th April
### General:
- Meeting on Teams:
    - Nico explained what he implemented on the flink data source side (polling opensky) and how it works.
    - Al and Grik explained how the go enpoint services work and were implemented so far.
    - Gio-R explained how the security and deployment pipeline works so far.
    - Discussed about not using bigquery and possible alternatives: 
        - CloudSQL witch a cost around 30$/month but storage and reliability are handled.
        - Container image with MySql database, need to find actual cloud storage (Google could storage?), need to manage reliability etc ourselves.
        - Other databases with built in reliability features like cassandra, same issue for actual storage, we need to setup the containers running it.
        - Firebase, Grik has already used it and is familiar with it, google service with free plan under number of requests. Better performance than bigquery. Data saving schema looks nice for use case.
    - Better defined the history API enpoint interface:
        - airspace/history?time=1h, 6h, 24h
        - airspace/history?from=UNIX&to=UNIX&resolution=1h, 1d
        - ?type=co2, distance
    - Discussed moving to trello for project board, due to trello offering phone app for mobile access.
    - Assigned things to do to teams:
        - Nico & enri:
            -  scala flink aggregation of distance and co2 every 5 minutes.
            -  decide which db to use depending on flink sink compatibility and general comparison.
        - Al & Grik:
            - continue implementing go API enpoint services, particularly aircraft list using pubsub.
        - Gio-R:
            - Continue work on deployment and security pipelines.
    - Decided to not meet in person because we currently didn't have questions for the tutor and had different tasks to handle already.
        
### Al & Grik:
- Learned how cloud pubsub works and how to create a subscription from go.
- Installed pubsub emulator for later testing of the application.
- Started go aircraft_list endpoint implementation. 
- Looked a bit into firebase as possible nosql database solution for 5 minutes distance and co2 data.
### Gio-R
- [pipeline] refactor workflows, fix workflow for pr
- [security:pipeline] look up hardening

# 30th April
### General:
- Discussed architecture for co2 and distance and concluded to:
    - To try to run the stream computation on the same flink cluster as the one generating the stream
    - Keep the two components separate enough to allow separate deployability
### Grik:
- Created Db on Firebase:
    - Crated the Collection airpace with the Document History, History Doc has six field of each of the requirments requests, the History Doc contains the Collection Records where inside there are a Document (atm with unix timestamp ID) for each records that we have to write on DB every 5 minutes.
- Implemented the specific reading and writing function related to the aircraft_history endpoint.
- Calculeted the response time of the Query on DB -> min 50ms, max 90ms, this result seems good.
### Gio-R
- [security:pipeline] Add ignore-unfixed to Trivy container scan (by using Trivy action instead of Azure)

# 1st May
### Al, Grik:
- Implemented reusable go functions to subscribe to Cloud PubSub topic.
- Implemented the pubsub listener in a gorutine that will update the internal list (protected by read/write lock).
- Implemented GET /airspace/aircraft/list handler that forwards internal list.
- Made configuration defined by environment variables.
- Learned how to use the PubSub Emulator.
- Modified pubsub emulator to publish the needed messages.
- Successfully tested the aircraft_list endpoint using the emulator.
- Started writing the multistage dockerfile for deployment but it's missing some stuff related to google secret management.
### Gio-R
- [security:pipeline] Add Dockle scan
- [security:pipeline, security:code] Add Spotbugs check for Maven projects

# 2nd May
### General:
### Al, Grik:
- Investigated firebase for operations over multiple data (sum of co2 distance):
    - Either compute client side pulling all the data
    - Or keep up to date sum values on database
    - To update the aggregation values you either do it from the one that is inserting the data in the first place or create a cloud function to do it.
- Cloud MySQL can be very expensive 170$/month but would be fairly easy to use.
        - Doesn't really scale well though.
- Bigquery is simply slow, 2-5 seconds for small datasets (with 5min x 30 days we are around 130Mb). Not usable.
- There are nosql column oriented databases available for deployment on the marketplace, and some cost around 50$/month. Other around 500$...
- Hosting our sql image is an option but we still pay the cost of operation and storage, plus have all the management time costs.
- Best solutions are:
    - Cloud SQL with attention to costs.
    - Firebase (basically free) but we pay in client side computations and larger messages.
    - Marketplace column based nosql, can cost as much as Cloud SQL or more. Still needs time to learn.
- Fixed aircraft_list environment variables to match the ones used by flink on the other side.
- Started looking into how to develop aircraft_position streams.
    - Many issues here. Cloud pubsub doesn't allow to directly connect from web clients (or we didn't find a way and it's explicitly advised against).
    - Options are:
        - Have flink create new streams for all aircraft and go just subscribes to the stream and forwards to the client.
        - Have flink only emit streams for the currently requested aircraft (need to communicate with go service)
        - Have go receive the complete aircraft msg and leave it to handle everything.
        - Use a websocket based pubsub solution like SocketCluster and have two go services, one that does the splitting, one that does the subscribing for the clients.
        - Use a library or implement our own websocket based pubsub server in go and handle everything on that service (no need to send 300msg/15 seconds on network)
### Al:
- Tested Aircraft Info service performance (n req/s):
    - If invalid icao is requested  (no database access), 48000/5s.
    - If valid icao is requested, 250/5s. This is ridiculously bad.
    - Improved database config to set it to immutable and improve cache.
    - Added database connection pooling to avoid blocking on the single connection from many threads.
    - Further testing and profiling revealed that bottleneck seems to be scanning the values from the query results into a struct.
    - Need to try with a different sqlite3 go library (that doesn't follow database/sql interfaces) to see if there are more performance there, or find alternative way to scan.
### Gio-R
- [security:pipeline] fix Java code analysis
- [security] start threat modeling
- [pipeline] look up Terraform, start set up of Terraform (insertion in workflow)
### Nico & enri:
- Added aircraft-list feature with list of aircraft emitted on the pubsub
- Started working on the State Manager component, found some problems in managing the big message that comes from the state source.
- Need to change the source of the message or to find a way to manipulate it to make it useful.


# 3rd May
### General:
- General meeting on teams:
    - Shared the work done by each sub team (Al+Grik, enri+nico, Gio-R)
    - Discussed about the database choices that we have (basically see previous day).
        - Decided in the end to try to use firebase:
            - Doesn't support summing data database side
            - Requires cloud functions to aggregate data and housekeeping
            - May not have ready FLINK sink
            - Is scalable out of the box
            - We don't need to handle the storage
            - Has very generous free tier
            - Is BASE rather than ACID which is what we need.
        - Need to define a schema for the data (historic co2 and distance data)
        - Find how to sink flink onto it.
        - Find how to could functions work.
    - Discussed about kubernetes and Terraform:
        - Cloud Run actually already does most of what kubernetes offers.
        - Kubernetes doesn't have initial free stuff from cloud run.
        - Terraform allows to do infrastructure config and setup on a higher level
        - Terraform isn't as popular as kubernetes, less professional interest in learning it.
        - From experience of Gio-R kubernetes can be rather hard to learn and work with.
        - Decided to use Cloud Run with terraform config for now, 
        - If we still have time in the end we can think about moving to kubernetes.
    - Discussed how to handle real-time aircraft positions:
        - Agreed that simplest solution is for:
            - Flink split current positions into 1 message for each aircraft 
            - Tag each message with an attribute containing the icao24 of the aircraft
            - Sink all messages on pubsub on a single topic every 15 seconds
            - Go Aircraft Position service will listen to client requests
            - Filter the pubsub messages by the Icao it is currently interested in
            - Use websockets to forward the received messages to the clients.
        - Problem: pubsub counts small msgs as 1Kb for billing,
        - 400 msg/15s * 1Kb. In 5 days we go over the 10GB free tier.
        - Costs are 40$ per TiB so not really prohibitive.
    - Discussed potential ways to handle realtime-history (1h, 6h, 24h):
        - Idea is to have Flink use windows to output the updated values every 5 minutes onto pubsub.
        - Go just listens to updated values from pubsub and return those to clients when requested.
        - Problem with 24h window loosing all data if flink goes down.
        - Pubsub can be set to retain 5m messages for 24h even when already aked.
        - Publish 5min data to pubsub and consume it from for the 1h,6h,24h windows.
        - If a window goes down use the seek feature of pubsub to replay messages from the last hour etc
        - Basically use pubsub to restore state of the big windows.
        - We can use windows for [1h,1h] and [24h,24h] and sink to database for 30d history (1h and 24h res)
### Gio-R
- [security] threat modeling
- [pipeline] continue trials of Terraform: add pubsub, add list service
- [code] modify aircraft_list to use json string instead of json file as credentials

# 4th May
### Al:
- Studied firestore documentation, concepts, how it works, how to use it effectively etc.
### Al, Grik:
- Defined how to store all the data in firestore.
- Started working on 30d history enpoint that queries firebase to return the 1h and 1d values to user.
- Implemented most of it, missing iterating over returned documents and forming the json.
### Gio-R
- [pipeline] try to deploy Flink on cloud run, found it is no good
- [pipeline, infrastructure] set up kubernetes
### Nico & enri:
- Managed to change the source message, deleting the Vectors object and sending all the Minimal States one by one.
- With the Minimal States source, managed to use the flink windows function to aggregate the aircraft list of two minutes of flights, emitting it to the pubsub as it was before.
- Managed to add the attributes element to the pubsub message of the coordinates, this was possibile changing the PubSubSink class made by google, adding the possibility of insert attributes on each message.

# 5th May
### Al, Grik:
- Completed 30d history endpoint using firestore for each query.
- Tested with google hosted firestore project with success.
- Added Dockerfile for 30d history go service.
- Started implementing realtime history (1h,6h,24h) using firestore realtime updates.
- Changed how realtime history is stored in firestore to use different docuements to improve performance on the go side.
### Gio-R
- [pipeline, infrastructure] set up kubernetes
- [pipeline, infrastructure] set up flink on kubernetes (no ha, session mode)
### Nico:
- Started working on the FirebaseSink for the aicraft list, need to use the sink interface to realize a custom one.

# 6th May
### General:
- Meeting on teams:
  - Discussed architecture for history calculation and realtime positions:
    - History calculation for 1h,6h,24h and 1d and 1h intervals will be done in a go service, that will also clean up the db.
    - Realtime position, flink will send one event for each aircraft, go service will have to create one subscription for each icao
### Al, Grik:
- Completed airspace daily history and tested over a live firestore instance.
- Changed aircraft list to use firestore instead of pubsub as the source of data.
- Started working on history back facing service in go.
### Gio-R
- [pipeline, infrastructure] set up flink on kubernetes (no ha, application mode), change to cluster nodes for memory requirements reasons
### Nico
- Managed to realize the firebase sink for the aircraft list component, need to adapt it for the other requirements.

# 7th May
### Al, Grik:
- Lot of progress done on go history calculator service implementation.
  - Implemented computing 1h, 6h, 24h values for cold load initialization from database.
  - Implemented listening to firestore changes to add the new 5minute value to the 3 sums.
  - Implemented timed job to remove every 5 minutes the values that have gone out of time range.
  - Implemented cron job to write 1h sums to db every hour.
  - Started implementing database old value cleanup
  - Started implementing 1d sum writing to db each day.
### Gio-R
- [pipeline, infrastructure] refine flink on kubernetes config
- [pipeline, infrastructure] add all services developed till now to terraform config
- [pipeline] make terraform apply run always in workflow
- [security:infrastructure] check tf state encryption (being on Google Storage, it is automatically basically encrypted)
### enri
- discussed api gateway, cloud endpoints, different solutions
- discussion about logging
# 8th May
### Gio-R
- [infrastructure] look at monitoring and logging
- [monitoring] start creating monitoring dashboards
### Nico & enri:
- Started working on the window functions to realize the aggregation on the 5 minutes bucket.

# 9th May
### Al, Grik:
- Completed history calculator service implementation.
  - Implemented 1d job handler to write 1d sum
  - Fixed various things that didn't work with the cron jobs
  - Implemented database cleanup batched jobs.
  - Added dockerfile for release image
  - Tested and fixed various bugs and did code cleanup.
- Looked at websocket libraries options for Go.
- Discussed how to best thread the go aircraft position service.
### Gio-R
- [monitoring] create monitoring dashboards
### Nico
- Managed to realize 5m aggregation for co2 and km buckets.

# 10th May
### Al, Grik:
- Started implementing aircraft position
- Spent time investigating best way to implement a pubsub model in go
- Looked into possible ready made solutions
### Nico & enri:
- Added a real value for calculate the co2 consumption in italian sky:
  - This value is based on the average co2 consumption of a Boeing 747 (90 kg per hour)
### Gio-R:
- [monitoring] explore Gatling as load test tool, define some load tests with it
- help Enri with debugging api gateway

# 11th May
### Al, Grik:
- Made considerable progress implementing aircraft positions service
  - Implemented pubsub listener
  - Implemented websocket writer
  - Implemented central hub to handle listener creation and management
### Gio-R:
- [code] refactor basic UI, create web server in Go
- [security] improve threat modeling

# 12th May
### Al, Grik, Gio-R:
- Made more progress implementing aircraft positions service:
  - Implemented cache to save last arrived value for newly registered clients so they don't have to wait for next update.
  - Implemented pubsub timeout
  - Created client structure and functions
  - Created timeout structure and functions
  - Made listener timeout after 30 seconds of no messages received.
  - Added a way to stop the timer if the listener stops for other reasons.
  - Added a read loop for the ws.
  - What is still missing:
    - Refactor WS writer
    - Stop both ws writer and reader if the other stops
    - Stop both ws writer and reader if pubsub listener stops
### AL:
- Wrote down updated document with the firestore data schema that is used by the various services.
- Wrote down the schema of the json responses of all the services.
### Nico:
- Changed json structures to make it coherent with other software features.
- Changed value type from Double to Int.
### Gio-R:
- [code] complete basic UI (requires testing)
- [code] update vulnerable go dependencies

# 13th May
### Al, Grik:
- Completed implementation work for aircraft position service:
  - Hopefully handle all failure possibilities:
	- Pubsub error
	- Pubsub timeout
	- WS reader error
	- WS reader close msg
	- WS writer error
  - Separated locks for listener:
	- one lock for cache
	- one lock for client list
  - Moved WS writer to own goroutine and
  - Implemented context for:
	- client goroutines
	- listener
	- timer
  - Implemented sending WS close message in case of server error
  - Code cleanup and function reordering
  - Added dockerfile
  - Things still to do:
    - Testing using pubsub emulator
    - Likely debug
    - Find a way to test client side
### Gio-R:
- [code, pipeline, infrastructure] change how authentication of the services works
- [code] correct websocket in ui

# 14th May
### Al, Grik:
- Did testing and debugging for positions service:
  - Set up the local pubsub emulator
  - Set up a way to test websockt connections
  - Spent time solving various bugs and problems.
  - Had to close the subscriptions otherwise successive ones would fail to create the sub.
  - Had to fix the filter syntax.
  - Tested the whole thing on a true pubsub project and it worked better there as it actually gave errors on the filter.
  - If a sub is closing and another client wants to open a new one it will currently crash.
  - A new connection will currently not show results until the new position arrives, 15s of potential delay.
    - Need to use uuids to create unique names for the subs to avoid conflict between consecutive connections.
    - Need to find a way to get older messages on a new subscription.
    - Need to test with concurrent ws clients for different and same icaos
### Gio-R:
- [infrastructure] try to fix permissions for kubernetes services

# 15th May
### Gio-R:
- [infrastructure] try to fix permissions for kubernetes services, noticed errors in flink application 

# 16th May
### Al, Grik:
- Worked on aircraft positions:
  - Implemented uuids for pubsub sub ids to avoid conflicting sub names
  - Implemented uuids for ws clients to be able to clearly distinguish them
  - Investigated pubsub retention policy to try get older messages but no luck:
    - A sub can't access messages published before the creation of the sub.
    - We need to filter the sub by only the icaos that interest us or we pay for 400 messages when we need 2.
    - You can't change the sub filter once the sub is created.
    - So we need to create a new sub for each icao.
    - But a new sub can't see older messages so user ends up waiting for up to 15 seconds for the update.
    - Changing this requires paying some cost somewhere so we are shelving this for now.
  - Fixed broken dockerfile building
  - Tested positions service using multiple concurrent clients, both with same icao and different icaos.
    - All cases resulted in correct behaviour.
  - Completed aircraft positions service and pushed to develop branch.
- Went to aircraft info to profile it for performance:
  - Big memory leak problem:
    - Each request would add memory which would not be freed. A few seconds of stress test requests put memory usage to 5GB
    - Determined that the leak was caused by bvinc/go-sqlite-lite, the sqlite3 go driver library we were using.
  - Big performance problem:
    - While requests with an invalid icao would be handled at 100000 Requests/s
    - Requests to present icaos would work at sub 50 Requests/s
    - Requests to valid but absent icaos would work at sub 30 R/s
  
  - Decided to move to bvinc/go-sqlite-lite for the driver.
    - It doesn't follow the database/sql interface and instead tries to follow sqlite3 concepts more closely for improved performance.
    - It doesn't do anything fancy like connection pooling, which was flawed in the database/sql implementation.
    - Is reported to be more performant than bvinc/go-sqlite-lite
    - Hopefully wouldn't suffer the same memory leak bug.
    - Switching solved the memory leak and somewhat improved the performance but still abysmal.
    - Now safely under 150MB at all times, usually around 50MB or lower (basically size of the db in memory)
  - Changed the sqlite access mode to Read Only and Immutable so that it would not use locks for concurrent requests.
  - Implemented connection pooling of 25 concurrent connections using prepared statements.
  - Still performance wasn't solved:
    - Good icao was now at 4000 R/s and a missing icao would do 50 R/s. Some icaos would do 80 R/s.
    - Concluded that sqlite3 was doing a linear search instead of using a balanced tree.
    - Realized that the database importing from csv didn't automatically index any of the columns as initially assumed.
  - Removed duplicated icaos in the csv and recreated the database with a unique index for icao24s.
  - Performance increased to ~90000 R/s across all cases.
  - Decided against using a cache of any kind since it would increase memory usage and current performance was deemed sufficient.

### Nico, enri:
  - Added a flink logger, in particular every reading or writing action is logged.
  - Added a pattern singleton strategy to manage the Firestore Instance concurrently.
  - Improved code indentation according to the Scala documentation.
  - Worked on api gateway
### Gio-R:
- [infrastructure] help Enri with api gateway terraform definition
- [infrastructure] add position service to Terraform

# 17th May

### Nico:
  - Corrected icao attributes in the messages sent
  - Corrected web UI behaviour in some situations.
### Gio-R:
- [infrastructure] add ui service, general testing

# 18th May

### Nico:
  - Corrected icao format in firestore database to make it coherent with json parsing.
### Gio-R:
- [infrastructure] fix node assignment based on memory on kubernetes

# 19th May
### Gio-R:
- [infrastructure] testing to find why flink isn't working

# 20th May
### General:
- Meeting on teams:
  - Discussed what is left to be done:
    - Complete API gateway integration
    - Complete adding logging to all services
    - Improve icao24 check against database injection
    - Complete web app (to work correctly on all services)
    - Improve look and usability of web app
    - Implement unit testing for flink
    - Perform load testing 
    - Perform some stress testing
    - Do costs analysis
    - Do scalability analysis
    - Do reliability analysis
    - Create presentation
  - Al + Grik: complete logging and fixes for go services.
  - Nico + enri + Grik: work on web app.
  - Nico + enri: implement unit testing for flink.
  - Gio-R: finalize deploy pipeline
  - Al+Gio-R: test deployment on different user and perform load testing, consider stress testing (costs limitations) etc.
### Al & Grik:
  - Implemented better icao24 check in aircraft info and positions.
  - Implemented logs in aircraft list
  - Implemented logs in 30d history
  - Implemented logs in realtime history
  - Implemented logs in history calculator
  - Changed 30d history to also return the values used for the interval and the resolution.
### Nico & enri:
  - Implemented web ui graphic interface through css.
  - Corrected some behavioural problem in the web ui.
### Gio-R:
- [infrastructure] found out google was removing my automatic role assignment for datastore access, fixed that by manually setting roles

# 21th May
### Al & Grik:
  - Solved conflicts between log changes and develop
  - Tested code after conflict solve.
  - Removed ADC env var check and instead always only use ADC as authorization
  - Merged logs and icao check changes into develop.
  - Removed all log related env vars to simplify deployment configuration.
### Gio-R:
- [infrastructure] api gateway feature merge
- [security] threat modeling

# 22th May
### Gio-R:
- [infrastructure] system testing, fix websocket because of API Gateway lack of support, add log roles
- [security] threat modeling

# 23th May
### Al (with help from Gio-R):
  - Set up terraform and everything needed to deploy on personal gcloud.
  - Followed instructions to test deployment on a different cloud fro scratch.
  - Diagnosed various bugs and issues with Gio-R that were encountered along the way.
  - Managed to get the infrastructure up but there were still a couple of issues to fix.
    - Airspace positions icao check was incorrect and was refusing valid icaos.
### Nico & enri:
  - Completed the web ui behaviour and added handling from problems in responses.


# 24th May
### Al (with help from the others):
- Refactored aircraft positions code to use different files for each structure (client, pubsublistener, hub, timer)
- Fixed incorrect Icao24 check in aircraft positions that was rejecting valid icaos.
- Fixed a terraform issue that wasn't pulling the correct image for flink
- Fixed a terraform API gateway configuration issue that was blocking access to static resources of web app.
- Tested Web app interface with the others, found some issues and improvements to handle:
  - Show selected icao in the aircraft list dropbox
  - Don't use alert when the websocket is disconnected.
  - Show sign of life when a request fails for some reason.
  - Show some indicator that the websocket is listening for positions.
  - Fix realtime history viewer to use timestamp instead of starttime.
  - Fix 30d history viewer to access "history": field of the json response.
### Gio-R:
- [infrastructure] tests,
- [infrastructue, pipeline] substitute latest tag when building Docker images with last change commit hash
- remove OpenSky API tests when building Flink images

#25th May
### Nico & enri:
  - Fixed all issues found on the web ui.
  - Studied balancing solutions with gcp
### Gio-R:
- [infrastructue, pipeline] substitute latest tag when building Docker images with last change commit hash

# 26th May
### Al (with help from Gio-R and enri):
- Tested changes to the web app.
- Tested changes in terraform api enabling
- Started learning how to use gatling to write load tests
### Nico & enri : 
  - Started implementing Unit Testing in flink
  - Found some issues in scala versions for scalatest

# 27th May
### Al & Grik:
- Wrote and tried some load testing scenarios using gatling:
  - Aircraft list
  - Aircraft list + Aircraft info
  - Airspace realtime history
- Had to fight a lot with gatling syntax, also having to recompile each time to check whether it actually worked (no intellisense).
- Performed stress testing for aircraft list.
- Performed stress testing for aircraft list locally after changing:
  - Storing the list in bytes to avoid conversion on request time
  - Avoid the conversion step inside the state.Write() call (shouldn't matter)
- Found some issues with container scaling and fixed it.
- Moved max container concurrency back to 100 by looking at stress testing results.
- Gatling seems to incur in some issues with high volume of requests (400 concurrent).
- Using hey (https://github.com/rakyll/hey) for stress testing seemed to work fine on the other had.


# 28th May
### Al:
- Local testing of gatling shows that it apparently runs out of virtual tcp ports causing errors and incorrect results.
- Using Hey instead did not incur in the problem
  - Hey local testing showed aircraft list able to sustain 500rps with 99% response time under 0.031 and average of 0.0023
- Changed aircraft info to avoid converting string to []byte in request handler. Store the list directly as byte array.
- Redeployed and tested on the deployed aircraft info using hey.
- Discussed with Gio-R about ability to clean up some left over things from deployment.
- Discussed with everyone about doing and keeping up a production deployment on one of our accounts and use that account only for the deployment hoping it would last.
- Tried registering for the 300 dollars free trial but it requires credit card (prepaid not ok) and paypal option failed with unsepcified error. Gio-R also had the same issue.
- Looked into perfKit to understand whether it was something useful to us, but it seems not at this stage since we already locked on the cloud provider.
- Identified an issue when trying to update a single service in the deployment (Gio-R found solution and fixed it).
- Continued with aircraft list and info stress tests to see whether they would start scaling:
  - Info service does seem to start scaling under heavy load (14 instances of 15 max at certain points), but not reliably.
  - List went to a max of 2 instances. It might be a problem of cpu utilization, very unreliably.
  - The CPU utilization is low even under heavy load so something else is the bottleneck?
  - Further local testing can see if bottleneck is app or something else.
  - Alternative is that the second service is failing on startup but there aren't logs suggesting it.
  - Testing without rate limiting requests to 500rpm got better response time results which makes no sense.
    - 100 threads, 40 0000 requests:
      - 10 seconds, 3670rps, 100% of requests < 0.779s response time, average of 0.026s.
  - For some reason rate limiting requests to 1 per second per thread is taking more time?
  - Perhaps because all the 500 requests happen at the exact same time so some are delayed, but still it doesn't make sense.
  - Maybe the 500 concurrent were triggering the scaling which slowed overall performance due to instance creation in the background.
- Talked with enri about cost estimation to model number of requests and accurately quantify resource usage for cloud run apps.
  - Most important factors that influence the cost are total number of requests and the CPU time for single request.
  - A service under constant 200rps 24/7 at 20ms per request would cost ~190$ a month. Those are very pessimistic numbers.
    - Both 200rps and 20ms are higher than the model and cpu time actual values.
  - Kubernetes on the other hand managed to cost more money today doing nothing than the could run services being stress tested.
- Tried stress testing realtime history service as well but found that the backend cluster had actually failed at some point:
  - No data was generated on the db for today
  - Looking at the log showed errors about IP_SPACE_EXHAUSTED. 
    - Gio-R had already encountered this before but measures should have been in place to avoid it so we don't know what went wrong yet.
    - Spent time trying to destroy the deployment but it failed and had to be cleaned up manually.
### Nico & enri:
  - Kept working on the implementation of unit testing in flink.
  - Found out how to implement scalatest in the Pom.xml
  - Started working on the cost analysis

# 29th May
### Al:
- Looked into high kubernetes costs from the day before 
- Found potential ways to reduce the costs a bit but ended up dicussing about hosting on premise.
- Gio-R created a docker-compose for flink and history-calculator to run locally
- Discussed with Gio-R about using single image registry and implementing automatic image publishing on github push.
- Al tested running back end on spare machine.
- Encountered and fixed various issues to start it.
- Finally started it crashed with socket timeout.
- Diagnosed the issue in various ways until we found that OpenSky API was responding after 60 seconds or giving bad gateway.
- Nico changed flink code to survive exceptions when calling OpenSky.
- Tested and iterated on the changes with Nico until the backend was able to survive without opensky.
- Liaisoned with Enri and Nico for their cost analysis regarding Firestore data access patterns and other values.
### Al & Grik:
- Deployed front facing services on cloud for stress and load testing.
- Tried helping Grik to get Gatling tests to work.
- Grik managed to set up websocket load testing but there were still issues with the ws not closing, so the test never ending.
### Nico & enri:
  - Completed cost analysis schema, now it only needs to be adapted to all the cases.
  - Searched examples of gcp cost calculation online
### Nico:
  - Adapted flink source to be resilient to issues with OpenSkyApi
### Gio-R:
- make GitHub workflows more configurable
- finish workflow hardening, set up Workload Identity Federation

# 30th May
### General:
- Meeting on teams:
  - Discussed what is left to do:
    - Complete loadtesting
    - Complete costs analysis 
    - complete stress testing
    - Deploy app on main
    - Start producing the presentations.
  - Discussed what to bring to presentation and how to split things to talk about
  - Focus on things that are important for the course, reliability, scalability, security, costs etc
    - Nico: 
      - Presentation of project objectives and architecture (requirements, expected load, architecture)
      - Explain limitations of time and budget
      - give overview of what every person did 
      - Start explaining the backend
      - Why flink
      - Choices during flink implementation
      - scalability of backend
      - reliability of backend (fault resistent)
      - Costs of backedn (flink is chunky)
    - Al:
      - Front facing services (using microservices rather than using monolithic application)
      - Objectives of front facing services
      - Language decision (use scala or something else?) (gin)
      - Distroless images
      - Aircraft info service
      - Database embedded and considered alternatives
      - Icao 24 check for database
      - Immutability
      - Positions service
      - Considered alternatives to the architecture and why we choose this.
      - Cloud Pub Sub and why
      - Limitations of PB
      - How wb are handled 
      - listener for each icao
      - icao check 
      - Subscirptions uuid
      - Handle gracefully error on ws read, ws write, pb err, pb timeout.
      - Usage of readWrite locks to allow high concurrency while avoiding inconsistent state.
      - scalability of positions 
      - reliability of positions
      - Logging
      - Load testing
      - stress testing
    - Grik:
      - The remaining services have to do with history and the aircraft list.
      - Big query to compute history. Very good on paper. Low complexity of code, db does all the work.
      - Testing big query bad perf
      
      (Al): Vabbè sono le 3:00 di notte, decidete poi voi se avete voglia o tempo di finire qui.
       
### Al, Grik:
- Completed implementation of loadtesting:
  - 2 new users per second using the app for 3 minutes, using all the available services. 250 concurrent active, 600 users in 5 minutes
  - Performed testing, found 95% optimal results, mean result below 100ms
  - Very few outlier errors (9 ws erros in 20k), some long resp times
### Al
- Continued monitoring local backend deployment for issues using logs.
  - Identified issue with 5m data having timestamps that weren't aligned to 5 minutes (clock drift of flink probably)
    - This created issues with the history calculator that would not be able to correctly pinpoint the documents later for subtraction operations.
    - Notified Nico who immediately managed to find a solution and fix it (subtract with previous timestamp to see if difference if 5m, if not approximate based on whether the difference is higher or lower than 5)
  - Identified potential issue with airplanes distance values (too high based on personal approximations)
  - Waited 02 AM to observe whether daily value and db cleanup worked correctly at the end of the day.
  - Identified an issue with database cleanup, old values were not deleted correctly.
    - Found and fixed the bug that was using time.Time vals instead of string dates in database query.
### Gio-R:
- Change to when container analysis is run

# 31th May
### Al:
- Consulted with Nico about the incorrect distance calculation.
- Nico found the issue and implemented a fix. 
- Tested the fix and verified that the new values were realistic.
- Deployed services on cloud for stress testing.
### Al & Grik:
- Identified all the endpoints to test (can't test ws due to most stress test tools not supporting them)
- Researched best practices and tools for stress testing
- Started performing stress testing using Hey on cloud deployed services:
  - 100 threads, 60s, from cable connected 8 core 16 threads machine.
- Results for most services where around 4000rps and with 3-12 replicated instances on cloud side. 
- Recorded result data for each endpoint using the same test parameters.
- Monitoring resource usage on test source machine we found that the uplink bandwidth was being a bottleneck (10MBps)
- Increasing the number of threads would only increase the latency due to more requests waiting for bandwidth.
- enpoints/positions/url showed higher latency and around 100 504 response errors. Highest latency was 15s.
  - Looking into the issue it appears that the gateway was not able to find the service instance for those cases for some reason.
  - This was highly repetable for only that endpoint, all other endpoint never showed this problem even with multiple tests.
  - Bandwidth consumption was very low for /url endpoint, and the code serving it is extremely simple. 
  - Tested the endpoint locally with impeccable performance and 0 errors.
  - We looked into potential configuration differences of the endpoint but found nothing.
  - We have no idea what the issue might be.
- Surprisingly monthly history performed exceptionally well considering it requires access to the db for each request.
- We looked into cloud based solutions to workaround the bandwidth limitation (all other group members have laptops and no cabled connection).
- Basically all of them require credit card registration and cost money or have too low loads offering for free tier.
- Gatling has enterprise trial for 2 weeks. Still have to see if it asks for credit card.
- Found that with Hey, if one request was stalling, the thread would stall and overall rps would drop.
### Al:
- Performed stress test with Hey at the same time as Gio-R to see whether the services would be able to hold (approx) double the load.
  - Both bandwidth were saturated and and the rps remained as high as tests from a single machine. 
  - So services seem to be able to scale much more than bandwidth.
  - Later asked another friend with 20MB in up and we managed to get 12000 cumulative requests per second.
- Looked for hey alternatives. Found wrk cited in various places by other developers.
  - wrk needs to be compiled and is linux only.
  - Used windows subsistem for linux to compile it (took 30m)
  - With wrk you can define the number of connection each thread handles, if one connection is stalling the thread continues to work on all the other ones.
  - Ran wrk on aircraft list with slightly better results than hey, but still bandwidth limited.
  - Ran wrk on enpoints/position/url. Same errors but overall better rps (800->2800)
- Consulted with Gio-R about finally pushing everything onto main.
- Did the PR and found that apparently logging also needs to have parameters validated.
- Ignored the problem for now to see if everything else worked correctly and it did.
### Gio-R and Nico:
- set up project to accept continuous deployment
### Nico:
- Fixed the problem in the distance and co2 calculation

# 1st June
### Al:
- Tried creating a docker-compose for front facing services to more easily test them locally.
  - Docker compose was getting stuck on attaching to the running containers, but they are distroless s they don't have a shell.
  - After some struggling finally gave up and started all the services manually.
- Used wrk to test all the services locally:
  - info, realtime history and endpoints/url were exceptional being around 100 000rps
  - list was a bit slower at 65 000 rps, likely due to the bigger message to send.
  - web UI was at 6k rps, we hypothesize due to the size of the data and the fact that it is serving files from the fs.
  - monthly history was predictably the slowest at 2k rps.
    - This is expected since it needs to query the db with each request, read the db data and re elaborate it for the user.
- Spend time trying to get gatling to work testing the websockets.
  - When it finally worked it registered that no messages were received
  - Dubiously assumed it to be ok since manual testing shows that it actually receives the messages but only after a few seconds.
  - Gatling is sadly unable to work at highloads (500rps) even on a local environment, the connections are simply refused outright.
  - Tested up to 200rps and it worked fine.
  - We don't have any tool to test this well. 
  - Only solution would be to develop our own tool and hope we don't mess up.
  - Time budget will not allow it.
  - As it is we are unable to stress test the websocket endpoint past 200rps. We have no reason to suspect issues but testing would be much better.
### Nico & enri:
  - Completed the cost analysis

# 2nd June 
### Al:
- Started deployment of app from github to start producing history values and watch for any issues.
- Used image of architecture from Gio-R on excalidraw to make high res image of architecture, (small refinements).
- Added image to repo readme.
- Changed number of minimal service instance from 0 to 1 to provide a more responsive experience to new users.
## Al & Grik:
- Started working together on presentation to split what to talk about each.
- Already started working on the slides. 

# 3rd June
### General:
- Meeting on teams:
  - Shared planned topics for each person and discussed how to optimize the presentation to avoid splitting talking too much.
  - Did a small preview for each person for the presentation. 
  - Discussed which topics to leave as additional slides, what to add or remove etc.
- Gio-R identified an issue with 30d-history 1d-bucked values recording hourly vals instead of daily vals.
- Al found and fixed the bug in the code.
## Al & Grik:
- Continued work on slides and presentation.

# xxth May
### General:
### Al:
### Gio-R:
### nico:
### Grik:
### enri: