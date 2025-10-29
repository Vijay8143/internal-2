pipeline {
    agent any
    environment {
        IMAGE = "vijayreddygoli811/my-web-app" // updated to your Docker Hub repo
        CRED_ID = "dockerhub" // <- Jenkins credentials id (username/password)
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Prepare Tag') {
            steps {
                script {
                    def gitShort = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.TAG = "${env.BUILD_NUMBER}-${gitShort}"
                }
            }
        }
        stage('Build Image') {
            steps {
                sh 'docker build -t ${IMAGE}:${TAG} .'
            }
        }
        stage('Login to Registry') {
            steps {
                withCredentials([usernamePassword(credentialsId: "${CRED_ID}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                }
            }
        }
        stage('Push Image') {
            steps {
                sh 'docker push ${IMAGE}:${TAG}'
                sh 'docker tag ${IMAGE}:${TAG} ${IMAGE}:latest || true'
                sh 'docker push ${IMAGE}:latest || true'
            }
        }
    }
    post {
        always {
            sh 'docker logout || true'
        }
    }
}