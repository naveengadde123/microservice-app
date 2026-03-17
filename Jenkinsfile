@Library('shared-lib') _

pipeline {
    agent any

    environment {
        IMAGE_NAME = "yourdockerhubusername/microservice:v1"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                buildDocker("${IMAGE_NAME}")
            }
        }

        stage('Push Docker Image') {
            steps {
                pushDocker("${IMAGE_NAME}")
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                deployK8s()
            }
        }

    }
}