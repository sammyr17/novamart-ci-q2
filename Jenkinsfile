pipeline {
    agent any

    environment {
        IMAGE_NAME = 'novamartsvc:1'
        CONTAINER_NAME = 'novamartsvc_container'
        HOST_PORT = '12216'
        CONTAINER_PORT = '5000'
    }

    stages {
        stage('Pre-check Docker') {
            steps {
                script {
                    def status = sh(script: 'docker --version', returnStatus: true)
                    if (status != 0) {
                        error 'Docker is not available on this Jenkins agent. Failing the build.'
                    }
                }
            }
        }

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME} ."
            }
        }

        stage('Run Container') {
            steps {
                // Stop and remove any existing container with the same name
                sh "docker ps -a -q -f name=${CONTAINER_NAME} | xargs -r docker stop || true"
                sh "docker ps -a -q -f name=${CONTAINER_NAME} | xargs -r docker rm || true"

                // Run new container
                sh "docker run -d --name ${CONTAINER_NAME} -p ${HOST_PORT}:${CONTAINER_PORT} ${IMAGE_NAME}"
            }
        }
    }
}
