
pipeline {
    agent any

    environment {
        APP_NAME = 'nodejs-cicd-app'
        IMAGE_NAME = 'nodejs-cicd-app'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                   docker run --rm \
                     -v "$WORKSPACE:/app" \
                     -w /app \
                     node:22-alpine \
                     sh -c "npm install && npm test"
                '''
              }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
                sh 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f ${APP_NAME} || true

                    docker run -d \
                      --name ${APP_NAME} \
                      --restart unless-stopped \
                      -p 3000:3000 \
                      ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD pipeline failed!'
        }
    }
}

