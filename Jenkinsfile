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
                echo 'Pushing Docker image to DockerHub...'
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker tag $IMAGE_NAME:latest $DOCKER_USER/$IMAGE_NAME:latest'
                    sh 'docker tag $IMAGE_NAME:latest $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER'
                    sh 'docker push $DOCKER_USER/$IMAGE_NAME:latest'
                    sh 'docker push $DOCKER_USER/$IMAGE_NAME:$BUILD_NUMBER'
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
        success {
            echo 'Pipeline finished successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
