pipeline {
    agent any

    environment {
        DOCKER_USER = ""sharmilan6
        APP_PORT = "8080" // Change to your app's internal port (e.g., 3000, 5000, 80)
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Push to Dev') {
            when {
                branch 'dev'
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh '''
                        echo "$PASS" | docker login -u "$USER" --password-stdin
                        docker build -t $DOCKER_USER/dev:latest .
                        docker push $DOCKER_USER/dev:latest
                    '''
                }
            }
        }

        stage('Build, Push & Deploy Prod') {
            when {
                anyOf {
                    branch 'master'
                    branch 'main'
                }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh '''
                        echo "$PASS" | docker login -u "$USER" --password-stdin
                        docker build -t $DOCKER_USER/prod:latest .
                        docker push $DOCKER_USER/prod:latest
                        docker stop capstone-app || true
                        docker rm capstone-app || true
                        docker run -d --restart=always -p 80:$APP_PORT --name capstone-app $DOCKER_USER/prod:latest
                    '''
                }
            }
        }
    }
}
