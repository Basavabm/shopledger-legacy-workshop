pipeline {
    agent any
    environment {
        PROJECT = 'shopledger-legacy-workshop'
        ADMIN_KEY = credentials('admin-key')
    }
    stages {
        stage('SonarQube Scan') {
            steps {
                script { env.SCANNER = tool 'sonar-scanner' }
                withSonarQubeEnv('sonarqube') {
                    sh '$SCANNER/bin/sonar-scanner -Dsonar.projectKey=shopledger -Dsonar.sources=backend,frontend -Dsonar.exclusions=**/node_modules/**,backend/data/**'
                }
            }
        }
        stage('Trivy File Scan') {
            steps {
                sh 'trivy fs --severity HIGH,CRITICAL .'
            }
        }
        stage('Build') {
            steps {
                sh 'docker compose -p $PROJECT build'
            }
        }
        stage('Trivy Image Scan') {
            steps {
                sh 'trivy image --severity HIGH,CRITICAL $PROJECT-backend'
                sh 'trivy image --severity HIGH,CRITICAL $PROJECT-frontend'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker compose -p $PROJECT up -d'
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
