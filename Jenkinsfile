pipeline {
agent any
environment {
DOCKER_IMAGE = "yourusername/node-calculator:v1"
CONTAINER_NAME = "calc-container"
}
stages {
stage('Clone Repo') {
steps {
git 'https://github.com/yourusername/node-calculator.git'
}
}
stage('Docker Login') {
steps {
withCredentials([usernamePassword(credentialsId: 'docker-cred',
usernameVariable: 'DOCKER_USER',
passwordVariable: 'DOCKER_PASS')]) {
sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
}
}
}
stage('Build Image') {steps {
sh 'docker build -t $DOCKER_IMAGE .'
}
}
stage('Push Image') {
steps {
sh 'docker push $DOCKER_IMAGE'
pipeline {
    agent any

    environment {
        IMAGE_NAME = "cal-app"
        DOCKERHUB_USER = "rajendraprasad123 "
    }

    stages {

        

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKERHUB_USER}/${IMAGE_NAME}")
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    sh 'docker run -d -p 3000:3000 ${DOCKERHUB_USER}/${IMAGE_NAME}'
                }
            }
        }
    }
}
