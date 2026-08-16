pipeline {
    agent any

    stages {
        stage('SSH Connection') {
            steps {
                bat 'echo SSH pipeline executed successfully'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}