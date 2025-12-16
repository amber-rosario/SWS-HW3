pipeline {
    agent {
        docker { image 'docker:23.0.6' } // prebuilt Docker image with Docker CLI
    }

    environment {
        IMAGE_NAME = "ambrsrio/chatapp"
        DOCKERHUB_CREDENTIALS = "dockerhub-credentials-id"
    }

    stages {
        stage('Cloning Git') {
            steps {
                checkout scm
            }
        }

        stage('Build and Tag') {
            steps {
                script {
                    echo "Building Docker image ${IMAGE_NAME}..."
                    def app = docker.build("${IMAGE_NAME}:latest") // Jenkins Docker build
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    echo "Pushing image ${IMAGE_NAME}:latest to Docker Hub..."
                    docker.withRegistry('https://registry.hub.docker.com', "${DOCKERHUB_CREDENTIALS}") {
                        docker.image("${IMAGE_NAME}:latest").push()
                    }
                }
            }
        }

        stage('Pull Image on Server') {
            steps {
                sh 'echo Pulling image on server...'
                // Here you can add your actual docker pull command if needed
                // sh "docker pull ${IMAGE_NAME}:latest"
            }
        }
    }
}

