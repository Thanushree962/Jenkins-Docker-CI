
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "ab"
        PYTHON = "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Running Python application...'

                bat """
                    "${PYTHON}" -m py_compile app.py
                """

                echo 'Python application syntax check successful.'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image...'

                bat """
                    docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest .
                """
            }
        }

        stage('4. Verify Docker Image') {
            steps {
                bat """
                    docker images ${REGISTRY}/${IMAGE_NAME}
                """
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                echo 'Pushing Docker image to registry...'

                bat """
                    docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
                """

                bat """
                    docker push ${REGISTRY}/${IMAGE_NAME}:latest
                """
            }
        }

        stage('6. Verify Registry') {
            steps {
                bat """
                    curl -f http://${REGISTRY}/v2/_catalog
                """

                bat """
                    curl -f http://${REGISTRY}/v2/${IMAGE_NAME}/tags/list
                """
            }
        }
    }

    post {

        success {
            echo """
            =====================================
               PIPELINE EXECUTION SUCCESSFUL
            =====================================
            Application : ${IMAGE_NAME}
            Registry    : ${REGISTRY}
            Build       : ${BUILD_NUMBER}

            Docker Images:
            ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}
            ${REGISTRY}/${IMAGE_NAME}:latest

            Image pushed successfully!
            =====================================
            """
        }

        failure {
            echo """
            =====================================
               PIPELINE EXECUTION FAILED
            =====================================
            Check Jenkins Console Output.
            =====================================
            """
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
