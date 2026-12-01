# DevOps Lab — Gestion des projets

## Project and current state

- Git repository: https://github.com/yassine1353/4ssa4-mlaouah (branch main)
- VM project path: /home/vagrant/DevOps-AppGestionDesProjets
- VM: Ubuntu 22.04, hostname ubuntu-server, 2 CPUs, 6144 MB RAM
- VM private address: 192.168.56.10
- Jenkins job: GestionProjetYassine
- Docker Hub image: yassine1353/yassinemlaouah-4ssa4-gestionprojets:latest

The supplied Jenkins screenshot showed build #1 running an inline Hello stage. The job has since been changed to Pipeline script from SCM and points to this repository, branch */main, script path Jenkinsfile. The Jenkinsfile now contains Checkout, Build, Tests, SonarQube Analysis, Docker Build, Docker Push, and Deploy stages.

## Verified results

| Component | Result |
| --- | --- |
| Maven package | ./mvnw clean install package -DskipTests completed successfully; jar is backend/target/backend-1.0.0.jar. |
| Maven tests | ./mvnw test completed successfully: 1 test, 0 failures, 0 errors, 0 skipped. |
| Application API | http://192.168.56.10:8081/entreprise/all responds with [] (currently no enterprise rows). |
| Actuator | /actuator/prometheus returns Spring/JVM metrics, including jvm_memory_used_bytes. |
| MySQL | Compose service mysql-db is running and healthy. |
| Prometheus | http://192.168.56.10:9090/targets has target spring-backend / backend-app:8081 UP; query up returned 1. |
| Grafana | http://192.168.56.10:3000 is running; datasource Prometheus is provisioned. Dashboard JVM (Micrometer) is available in folder DevOps Lab. |
| SonarQube | http://192.168.56.10:9000/api/system/status reports version 9.9.8.100196, status UP. |
| Jenkins | http://192.168.56.10:8080 (or host forwarded port http://localhost:8081) is active. Jenkins can run Docker. |
| Vagrant | The private network and port forward are configured in the host Vagrantfile; guest memory is 6144 MB. |

Grafana dashboard UID is jvm-micrometer-4701; URL is http://192.168.56.10:3000/d/jvm-micrometer-4701/jvm-micrometer. Its JSON and provider configuration are in monitoring/grafana/provisioning/dashboards/. Compose stores Grafana state in the named volume grafana-data, so container restarts keep imported dashboards. The HTTP panels previously displayed data. JVM metrics are present in Prometheus, but JVM panels were observed without data in the UI during an earlier check; visually recheck after opening the dashboard.

The backend properties were corrected so spring.jpa.properties.hibernate.format_sql=true and server.port=8081 are separate valid settings. The application name metric tag is backend. Compose services use restart: unless-stopped.

## Remaining actions to complete the CI run

A successful end-to-end Jenkins build has not been run yet. Jenkins build #4 checked out the pushed revision and passed Checkout, Maven Build, and Tests, then stopped at SonarQube Analysis with the message “No credentials specified.” The Jenkins credential ID sonar-token is not present, so no Sonar analysis or Quality Gate result is claimed. The configured SonarQube server is named sonarqube and uses URL http://localhost:9000. Build #3 used the older revision: Maven and tests passed and Docker Hub login succeeded, but Docker image upload failed when the registry connection was reset. Retry the pipeline after credentials are configured and network connectivity is available. The Jenkins credential ID dockerhub-creds is present, and its login stage succeeded.

1. Open SonarQube at http://192.168.56.10:9000. Sign in with the initial admin / admin login and change the password in the browser.
2. In SonarQube, open My Account → Security, generate a user token, and copy it directly into Jenkins. Do not paste it into chat, this README, Git, or a terminal command.
3. In Jenkins open Manage Jenkins → Credentials → System → Global credentials (unrestricted) → Add Credentials. Add a Secret text credential with ID sonar-token; paste the Sonar token into its Secret field and save.
4. Check the existing dockerhub-creds entry at the same credentials page. It must be Username with password, username yassine1353, and a valid Docker Hub access token as the password. If it is absent or invalid, update/create it using the same ID.
5. Open GestionProjetYassine → Build Now. Check each stage; a successful run should finish Sonar analysis, build and push the image, then run docker compose -p devops-appgestiondesprojets up -d --build.
6. In SonarQube confirm project key gestion-projets and its Quality Gate. In Grafana reopen the dashboard and confirm the application/instance filters and graphs.
7. Save evidence screenshots for the report: Sonar project/Quality Gate, successful Jenkins stages, Docker Hub image tags, API response, Prometheus target UP, and Grafana dashboard.
8. The lab statement Projet-DevOps.pdf was not present in the supplied attachments or project directory during this work, so the implementation could not be compared against its exact rubric. Add that PDF and check any rubric-specific naming or deliverables before final submission.

Do not change or share passwords/tokens in this repository. Initial lab defaults visible in the existing Compose/project configuration include MySQL root/root and Grafana admin/admin; change defaults before exposing these services outside the private lab network. SonarQube's previous embedded-database container has been retained, stopped, as sonarqube-legacy-embedded-db; the active fresh sonarqube container reports UP.

## Service URLs

| Service | URL |
| --- | --- |
| Jenkins (private VM address) | http://192.168.56.10:8080 |
| Jenkins (host forwarded port) | http://localhost:8081 |
| SonarQube | http://192.168.56.10:9000 |
| Backend API | http://192.168.56.10:8081/entreprise/all |
| Backend Prometheus metrics | http://192.168.56.10:8081/actuator/prometheus |
| Prometheus | http://192.168.56.10:9090 |
| Prometheus targets | http://192.168.56.10:9090/targets |
| Grafana | http://192.168.56.10:3000 |
| Grafana JVM dashboard | http://192.168.56.10:3000/d/jvm-micrometer-4701/jvm-micrometer |

## Terminal command record

Commands below are intended for Windows host or Ubuntu guest as indicated. Secrets are deliberately represented by placeholders; never replace them with actual token values in shared command history.

### Windows host — Vagrant and network

    cd C:\Users\yassi\Desktop\4SSA4
    vagrant status
    vagrant reload
    vagrant ssh
    Test-NetConnection -ComputerName 192.168.56.10 -Port 9000
    Test-NetConnection -ComputerName 192.168.56.10 -Port 8080
    Test-NetConnection -ComputerName 192.168.56.10 -Port 3000
    Test-NetConnection -ComputerName 192.168.56.10 -Port 9090

The host Vagrantfile has private_network address 192.168.56.10, forwarded guest Jenkins port 8080 to host port 8081, memory 6144, and CPUs 2.

### Ubuntu guest — status and SonarQube recovery

    hostname -I
    free -m | head -2
    docker ps -a
    sudo sysctl -w vm.max_map_count=262144
    echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-sonarqube.conf
    sudo sysctl --system
    docker start sonarqube
    docker rename sonarqube sonarqube-legacy-embedded-db
    docker run -d --name sonarqube --restart unless-stopped -p 9000:9000 sonarqube:lts-community
    curl -s http://localhost:9000/api/system/status

The old SonarQube container was kept for reversibility after its embedded database could not be migrated. The replacement active container is named sonarqube.

### Ubuntu guest — build, run, and inspect the application

    cd ~/DevOps-AppGestionDesProjets
    cd backend
    chmod +x mvnw
    ./mvnw clean install package -DskipTests
    ./mvnw test
    cd ..
    docker compose up -d
    docker compose up -d --build backend
    docker compose ps
    docker compose config --quiet
    docker update --restart unless-stopped mysql-db backend-app prometheus grafana
    curl -s http://localhost:8081/entreprise/all
    curl -s http://localhost:8081/actuator/prometheus

### Ubuntu guest — Prometheus and Grafana checks

    curl -s http://localhost:9090/api/v1/targets
    curl -s 'http://localhost:9090/api/v1/query?query=up'
    curl -s -u admin:admin http://localhost:3000/api/datasources
    curl -s -u admin:admin http://localhost:3000/api/search
    docker compose restart grafana
    docker restart grafana
    docker logs --tail 60 grafana

Grafana's dashboard import endpoint was used with the dashboard JSON wrapped as {"dashboard": <dashboard-json>, "overwrite": true} and posted to /api/dashboards/db. The dashboard is now stored in Grafana's named volume and provisioned from the repository JSON.

### Jenkins checks and plugin setup

Jenkins was restarted after installing compatible SonarQube Scanner and Docker Pipeline plugins (plus their dependencies). Git, Pipeline, and Docker access were checked for the Jenkins service account.

    sudo systemctl restart jenkins
    sudo systemctl is-active jenkins
    sudo -u jenkins docker ps
    sudo grep -E 'sonarqube|localhost:9000|sonar-token' /var/lib/jenkins/hudson.plugins.sonar.SonarGlobalConfiguration.xml

The Jenkinsfile uses this Sonar command inside its Sonar stage:

    ./mvnw sonar:sonar -Dsonar.projectKey=gestion-projets

Jenkins supplies the Sonar URL and token through withSonarQubeEnv('sonarqube'); do not put a token in the command line or this file.

### Git publishing

    git status --short --branch
    git add -A
    git commit -m "Complete DevOps pipeline and lab documentation"
    git push origin main

## File map

- Jenkinsfile — SCM pipeline: checkout, Maven package, tests, SonarQube analysis, Docker build/push, Compose deployment.
- docker-compose.yml — MySQL, backend, Prometheus, Grafana services and Grafana named volume.
- backend/Dockerfile — backend container image build.
- backend/src/main/resources/application.properties — backend defaults, actuator metrics, and port.
- monitoring/prometheus.yml — Prometheus scrape job for backend-app:8081.
- monitoring/grafana/provisioning/datasources/datasource.yml — Prometheus datasource.
- monitoring/grafana/provisioning/dashboards/provider.yml — Grafana dashboard provider.
- monitoring/grafana/provisioning/dashboards/jvm-micrometer-4701.json — JVM (Micrometer) dashboard definition.
- readme.md — lab state, validation, outstanding steps, URLs, and command record.
