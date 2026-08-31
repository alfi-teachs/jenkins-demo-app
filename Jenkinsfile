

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

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}


