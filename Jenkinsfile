pipeline{
    agent any

    environment {
        CONTAINER_NAME = "nestjs-app"
        IMAGE_NAME = "nestjs-image"
        EMAIL_ID = "souravpundirgmr@gmail.com"
        PORT = "3000"
    }

    stages {
        stage('Clone Repo'){
            steps{
                git branch: 'main' , url: 'https://github.com/Sourabh-sp/cicd.git'
            }

        }

        stage('Build Docker Image'){
            steps{
                sh 'docker build -t $IMAGE_NAME .' 
            }
        }
        stage('Stop/Remove previous Container'){
            steps{
                sh '''
                    docker stop $CONTAINER_NAME || true
                    docker rm $CONTAINER_NAME || true

                '''
            }
        }
        stage('Run the Docker Container'){
            steps{
                sh '''
                    docker run -d -p ${PORT}:${PORT} --name $CONTAINER_NAME $IMAGE_NAME
                '''
            }

        }
        stage('Notify on Email_ID'){
            steps{
                emailext(
                    subject: "NestJS App Deployed Successfully on EC2",
                    body: "Your NEST JS app has been Deployment successfully on http://13.48.30.65:${PORT}/",
                    to: "${EMAIL_ID}"
                )
            }

        }
    }

}