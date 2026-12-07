
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"C:\\Users\\SANDEEP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t devops-app01:v2 .'
            }
        }
    }
}
