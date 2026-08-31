

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out application code...'
            }
        }

        stage('Run Application') {
            steps {
                sh 'sh app.sh'
            }
        }
    }
    
    stages {
        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t jenkins-demo-app:latest .'
            }
        }

        stage('Run Docker Container') {
            steps {
                echo 'Running Docker container...'
                sh 'docker run --rm jenkins-demo-app:latest'
            }
        }
    
   
        stage('verify Docker Image') {
            steps {
                sh 'docker images jenkins-demo-app'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}


