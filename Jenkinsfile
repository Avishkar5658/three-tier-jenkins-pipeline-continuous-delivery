
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Docker Check') {
            steps {
                sh '''
                    echo "Checking Docker installation..."
                    docker --version
                    docker compose version
                '''
            }
        }

        stage('Build and Deploy') {
            steps {
                echo 'Building and deploying application'

                sh '''
                    docker compose config -q

                    docker compose up -d --build --remove-orphans
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Checking running containers..."

                    docker compose ps

                    echo "Checking application response..."

                    curl --retry 12 \
                         --retry-delay 5 \
                         --retry-connrefused \
                         -f http://127.0.0.1/
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Jenkins console output.'
        }
    }
}
