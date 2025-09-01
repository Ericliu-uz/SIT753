pipeline {
    agent any

    environment {
        DIRECTORY_PATH = 'C:/Users/Jiuqi/Desktop/S753/Deakin-Unit-Page/index.html' 
        TESTING_ENVIRONMENT = 'staging-server' 
        PRODUCTION_ENVIRONMENT = 'production-Eric-Liu' 
    }

    stages {
        stage('Build') {
            steps {
                echo "Fetch the source code from the directory path specified by the environment variable: ${env.DIRECTORY_PATH}"
                echo "Compile the code and generate any necessary artefacts"
            }
        }
        stage('Test') {
            steps {
                echo "Unit tests"
                echo "Integration tests"
            }
        }
        stage('Code Quality Check') {
            steps {
                echo "Check the quality of the code"
            }
        }
        stage('Deploy') {
            steps {
                echo "Deploy the application to a testing environment specified by the environment variable: ${env.TESTING_ENVIRONMENT}"
            }
        }
        stage('Approval') {
            steps {
                // Simulate a manual approval by waiting for 10 seconds
                sleep 10
            }
        }
        stage('Deploy to Production') {
            steps {
                echo "Deploying the application to the production environment: ${env.PRODUCTION_ENVIRONMENT}"
            }
        }
    }
}