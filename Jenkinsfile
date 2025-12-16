pipeline {
    agent {
        docker { image 'docker:23.0.6' } // prebuilt Docker image
    }
    stages {
        stage('Build') {
            steps {
                sh 'docker build -t ambrsrio/chatapp:latest .'
            }
        }
    }
}
        stage('Cloning Git') {
            steps {
                checkout scm
            }
        }

      stage('BUILD-AND-TAG') {
            steps {
                script {
                    // Build Docker image using Jenkins Docker Pipeline API
                    echo "Building Docker image ${IMAGE_NAME}..."
                    app = docker.build("${IMAGE_NAME}")
                    app.tag("latest")
                }
            }
        }
        
        stage('POST-TO-DOCKERHUB') {   
            steps {
                script {
                    echo "Pushing image ${IMAGE_NAME}:latest to Docker Hub..."
                    docker.withRegistry('https://registry.hub.docker.com', "${DOCKERHUB_CREDENTIALS}") {
                        app.push("latest")
                    }
                }
            }
        }


        stage('Pull-image-server') {
            steps {
                sh 'echo Pulling image on server...'
            }
        }



    }  
} 
