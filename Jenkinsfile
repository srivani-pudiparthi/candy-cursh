pipeline {

    agent any

    environment {
        IMAGE_NAME = "candy-spark"
        CONTAINER_NAME = "candy-spark-app"
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo "Getting code from GitHub"
                checkout scm
            }
        }


        stage('Build Docker Image') {
            steps {
                echo "Building Docker Image"

                sh '''
                docker build -t ${IMAGE_NAME}:latest .
                '''
            }
        }


        stage('Deploy Application') {
            steps {

                echo "Deploying Container"

                sh '''

                docker stop ${CONTAINER_NAME} || true

                docker rm ${CONTAINER_NAME} || true


                docker run -d \
                --name ${CONTAINER_NAME} \
                -p 80:80 \
                ${IMAGE_NAME}:latest

                '''
            }
        }

    }


    post {

        success {
            echo "Candy Spark Deployment Successful 🚀"
        }

        failure {
            echo "Deployment Failed ❌"
        }

    }

}
