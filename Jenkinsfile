
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker Image'
                bat 'docker build -t nikki-website:v1 .'
            }
        }

        stage('Test') {
            steps {
                echo 'Docker image build completed'
                bat 'docker images'
            }
        }
    }
}
