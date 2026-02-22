
pipeline {
    agent any

    environment {
        IMAGE_NAME = "your-dockerhub-username/devops-real-project"
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/your-username/devops-real-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Push Image') {
            steps {
                withDockerRegistry([ credentialsId: 'dockerhub', url: '' ]) {
                    sh 'docker push $IMAGE_NAME'
                }
            }
        }
    }
}
