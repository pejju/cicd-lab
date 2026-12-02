pipeline {
    agent any
    environment {
        IMAGE = "cicd-lab:${BUILD_NUMBER}"
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { sh 'docker build -t $IMAGE .' }
        }
        stage('Test') {
            steps { sh 'docker run --rm $IMAGE python -m pytest -v' }
        }
        stage('Deploy') {
            steps {
                sh '''
                  docker rm -f cicd-lab || true
                  docker run -d --name cicd-lab -p 5000:5000 $IMAGE
                  sleep 3
                  docker exec cicd-lab python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000/health').read().decode())"
                '''
            }
        }
    }
    post {
        success { echo 'Deployed: app running on port 5000' }
        failure { echo 'Pipeline failed' }
    }
}
