
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    environment {
        APP_NAME = 'nodejs-cicd-app'
        IMAGE_NAME = 'nodejs-cicd-app'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Node.js dependencies'

                sh '''
                    docker run --rm -v "$WORKSPACE:/app" -w /app node:22-alpine npm install
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'

                sh '''
                    docker run --rm -v "$WORKSPACE:/app" -w /app node:22-alpine npm test
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh '''
                    docker build -t "$IMAGE_NAME:$BUILD_NUMBER" -t "$IMAGE_NAME:latest" .
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'

                sh '''
                    docker rm -f "$APP_NAME" || true

                    docker run -d --name "$APP_NAME" --restart unless-stopped -p 3000:3000 "$IMAGE_NAME:$BUILD_NUMBER"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Verifying application'

                sh '''
                    sleep 3
                    docker ps --filter "name=$APP_NAME"
                    curl --fail http://localhost:3000/
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD pipeline failed. Check console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
