pipeline {
    agent any

    environment {
        IMAGE = 'yassine1353/yassinemlaouah-4ssa4-gestionprojets'
        DOCKERHUB = credentials('dockerhub-creds')
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Build') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw && ./mvnw clean package -DskipTests'
                }
            }
        }

        stage('Tests') {
            steps {
                sh '''
                    docker start mysql-db || true
                    until [ "$(docker inspect -f '{{.State.Health.Status}}' mysql-db)" = "healthy" ]; do sleep 3; done
                '''
                dir('backend') {
                    sh './mvnw test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('sonarqube') {
                        sh './mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.projectKey=gestion-projets'
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest backend'
            }
        }

        stage('Docker Push') {
            steps {
                sh 'echo $DOCKERHUB_PSW | docker login -u $DOCKERHUB_USR --password-stdin'
                sh 'docker push $IMAGE:$BUILD_NUMBER'
                sh 'docker push $IMAGE:latest'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose -p devops-appgestiondesprojets up -d --build'
            }
        }
    }

    post {
        always { sh 'docker logout || true' }
    }
}
