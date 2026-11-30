pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build Docker images') {
            steps {
                sh 'docker compose build'
            }
        }
    }
}
