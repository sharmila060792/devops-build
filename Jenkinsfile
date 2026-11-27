pipeline {
    agent any

    environment {
        DOCKER_USER = "sharmilan6"
        APP_PORT = "80"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Push to Dev') {
            when {
                expression { env.GIT_BRANCH == 'origin/dev' || env.GIT_BRANCH == 'dev' }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_PASS_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_PASS_USER" --password-stdin
                        docker build -t $DOCKER_USER/project1_dev:latest .
                        docker push $DOCKER_USER/project1_dev:latest
                    '''
                }
            }
        }

        stage('Build, Push & Deploy Prod') {
            when {
                expression { env.GIT_BRANCH == 'origin/main' || env.GIT_BRANCH == 'origin/master' }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_PASS_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_PASS_USER" --password-stdin
                        docker build -t $DOCKER_USER/project1_prod:latest .
                        docker push $DOCKER_USER/project1_prod:latest
                        docker stop capstone-app || true
                        docker rm capstone-app || true
                        docker run -d --restart=always -p 80:$APP_PORT --name capstone-app $DOCKER_USER/prod:latest
                    '''
                }
            }
        }
    }
}
