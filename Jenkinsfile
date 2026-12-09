pipeline {
    agent any

    environment {
        IMAGE_NAME = 'tkachenkoapp'
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t $IMAGE_NAME:latest .'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'docker run --rm $IMAGE_NAME:latest | grep "Hello from Dockerfile"'
                echo 'Tests passed!'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploy stage (local)'
                sh 'docker images | grep $IMAGE_NAME'
            }
        }
    }
}
