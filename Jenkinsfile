pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and test') {
            steps {
                echo 'Checking java application'
                bat 'java app.java'
            }
        }



        stage('check code verifyability') {
            steps {
               echo 'checking pipeline..'
              bat 'echo " java pipeline executed successfully" '
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully'
        }

        failure {
            echo 'CI Pipeline failed'
        }
    }
}
