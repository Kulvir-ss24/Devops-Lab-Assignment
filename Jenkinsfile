pipeline {
    agent any
    triggers {
        pollSCM('H/2 * * * *')
    }
    stages {
        stage('1. GitHub source code checkout') {
            steps {
                checkout scm
            }
        }
        stage('2. Python code validation') {
            steps {
                bat 'python pyapp.py'
            }
        }
        stage('3. Docker image build') {
            steps {
                bat 'docker build -t saggusaab24/docker-labs:python-lab .'
            }
        }
        stage('4. Docker image push to Docker Hub') {
            steps {
                bat 'docker push saggusaab24/docker-labs:python-lab'
            }
        }
        stage('5. Application deployment') {
            steps {
                bat 'docker compose up -d'
            }
        }
        stage('6. Build verification') {
            steps {
                bat 'docker ps -a'
            }
        }
    }
}
