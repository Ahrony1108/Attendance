pipeline {

    agent any

    environment {

        IMAGE_NAME="attendance-app"

    }

    stages {

        stage('Checkout') {

            steps {

                git branch: 'main',
                url: 'https://github.com/your-username/sign-in-sign-out.git'

            }

        }

        stage('Build Docker Image') {

            steps {

                sh 'docker build -t $IMAGE_NAME .'

            }

        }

        stage('Run Container') {

            steps {

                sh '''
                docker stop attendance-app || true
                docker rm attendance-app || true

                docker run -d \
                --name attendance-app \
                -p 8080:80 \
                attendance-app
                '''

            }

        }

    }

}