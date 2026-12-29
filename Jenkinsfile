pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'docker compose -p shopledger-legacy-workshop build'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker compose -p shopledger-legacy-workshop up -d'
            }
        }
        stage('Smoke Test') {
            steps {
                sh 'sleep 5'
                sh 'curl -f http://localhost:8081/api/reports/dashboard'
            }
        }
    }
}
