pipeline {
    agent any

    environment {
        DOCKERHUB_USER = "YOUR_DOCKERHUB_USERNAME"   // replace this
        IMAGE_NAME = "flask-demo"
        IMAGE_TAG = "latest"
    }

    triggers {
        // This will trigger a build whenever SCM (GitHub) detects changes
        pollSCM('H/2 * * * *')   // check every 2 minutes (adjust as needed)
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo "Fetching latest code from GitHub..."
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG .'
            }
        }

        stage('Run Container') {
            steps {
                echo "Running container for verification..."
                sh 'docker run -d -p 5001:5001 $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG'
                sh 'sleep 5 && docker ps'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo "Pushing image to Docker Hub..."
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo $DH_PASS | docker login -u $DH_USER --password-stdin'
                    sh 'docker push $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG'
                }
            }
        }
    }

    post {
        always {
            echo "Cleaning up..."
            sh 'docker stop $(docker ps -q) || true'
            sh 'docker image prune -f || true'
        }
    }
}
