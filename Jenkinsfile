pipeline {
    // Run on any available Jenkins agent
    agent any

    // Optional: Define environment variables
    environment {
        APP_NAME = 'my-dummy-app'
        APP_ENV  = 'staging'
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Checking out source code for ${env.APP_NAME}..."
                // Jenkins automatically checks out SCM when using Multibranch or Pipeline from SCM
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'echo "Simulating build step (e.g., mvn package, npm run build)"'
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests...'
                sh 'echo "Simulating unit tests..."'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying ${env.APP_NAME} to ${env.APP_ENV}..."
                sh 'echo "Simulating deployment..."'
            }
        }
    }

    // Actions to run after the stages complete
    post {
        always {
            echo 'Pipeline finished. Cleaning up workspace...'
        }
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
