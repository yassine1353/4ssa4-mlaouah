pipeline {
    agent any
    environment {
        IMAGE = 'yassine1353/yassinemlaouah-4ssa4-gestionprojets'
        DOCKERHUB = credentials('dockerhub-creds')
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Maven clean') {
            steps { dir('backend') { sh 'chmod +x mvnw && ./mvnw clean' } }
        }
        stage('Maven install / package') {
            steps { dir('backend') { sh './mvnw install package -DskipTests' } }
        }
        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('sonarqube') {
                        sh './mvnw sonar:sonar -Dsonar.projectKey=gestion-projets'
                    }
                }
            }
        }
        stage('Docker build') {
            steps {
                sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest backend'
            }
        }
        stage('Docker push') {
            steps {
                sh 'echo $DOCKERHUB_PSW | docker login -u $DOCKERHUB_USR --password-stdin'
                sh 'docker push $IMAGE:$BUILD_NUMBER'
                sh 'docker push $IMAGE:latest'
            }
        }
        stage('Deploy') {
            steps { sh 'docker compose up -d' }
        }
    }
    post {
        always { sh 'docker logout || true' }
    }
}
