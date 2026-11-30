pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { dir('backend') { sh 'chmod +x mvnw && ./mvnw clean package -DskipTests' } }
        }
        stage('Tests') {
            steps { dir('backend') { sh './mvnw test' } }
        }
        stage('Docker Build') {
            steps { sh 'docker compose build' }
        }
        stage('Deploy') {
            steps { sh 'docker compose up -d' }
        }
    }
}
