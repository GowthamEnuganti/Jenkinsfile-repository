pipeline {
    agent any

    environment {
        FRONTEND_REPO = "https://github.com/GowthamEnuganti/repository-frontend.git"
        BACKEND_REPO  = "https://github.com/GowthamEnuganti/repository-backend.git"
        S3_BUCKET     = "my-frontend-bucket-123478"
        BACKEND_HOST  = "ubuntu@10.0.1.18"
        IMAGE_NAME    = "hr-backend"
    }

    stages {

        stage('Checkout Frontend') {
            steps {
                git branch: 'main', url: "${FRONTEND_REPO}"
            }
        }

        stage('Deploy Frontend to S3') {
            steps {
                sh 'aws s3 sync . s3://$S3_BUCKET --delete'
            }
        }

        stage('Checkout Backend') {
            steps {
                dir('backend') {
                    git branch: 'main', url: "${BACKEND_REPO}"
                }
            }
        }

        stage('Build Backend Docker Image') {
            steps {
                dir('backend') {
                    sh 'docker build -t $IMAGE_NAME .'
                }
            }
        }

        stage('Deploy Backend to EC2') {
            steps {
                sshagent(['backend-ec2-key']) {
                    sh '''
                    docker save $IMAGE_NAME | ssh -o StrictHostKeyChecking=no $BACKEND_HOST docker load
                    ssh $BACKEND_HOST "
                        docker stop hr-backend || true &&
                        docker rm hr-backend || true &&
                        docker run -d -p 5000:5000 --name hr-backend $IMAGE_NAME
                    "
                    '''
                }
            }
        }
    }
}
