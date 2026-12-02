pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "ABCXYZ"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'C:\Users\STUDENT\AppData\Local\Programs\Python\Python313\python.exe'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "docker build -t ${Local-REGISTRY}/${ABCXYZ}:${1} -t ${Local-REGISTRY}/${ABCXYZ}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "docker push ${Local-REGISTRY}/${ABCXYZ}:${1}"
                bat "docker push ${Loca-REGISTRY}/${ABCXYZ}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${Local-REGISTRY}/${ABCXYZ}:${1} is available locally and in the registry."
        }
    }
}
