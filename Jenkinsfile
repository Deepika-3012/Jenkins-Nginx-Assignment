
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Nginx Docker Image...'
                sh 'docker build -t jenkins-nginx:latest .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Docker Image...'
                sh 'docker image inspect jenkins-nginx:latest'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Nginx Container...'
                sh 'docker rm -f jenkins-nginx || true'
                sh 'docker run -d -p 8082:80 --name jenkins-nginx jenkins-nginx:latest'
            }
        }
    }
}
