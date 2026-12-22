pipeline {
    agent any
    environment {
        STUDENT_ID = "2500018"
        IMAGE_NAME = "finpay-gateway-2500018"
        CONTAINER_NAME = "finpay-service-2500018"
        SONAR_PROJECT_KEY = "FinPay_2500018"
        SONAR_HOST = "http://localhost:9000"
    }
    stages {
        stage('Checkout') {
            steps {
                echo "Checking out FinPay-Gateway for Farooq (${STUDENT_ID})"
                sh 'ls -la'
            }
        }
        stage('Build Validation') {
            steps {
                echo "Validating config/gateway.json..."
                sh 'python3 -m json.tool config/gateway.json > /dev/null'
            }
        }
        stage('SonarQube Security Scan') {
            steps {
                sh """
                sonar-scanner \
                  -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                  -Dsonar.sources=. \
                  -Dsonar.host.url=${SONAR_HOST} \
                  -Dsonar.login=sqp_79c471675d6cfe216eaff5992e71ee594149116f
                """
            }
        }
        stage('Quality Gate Enforcement') {
            steps {
                script {
                    def status = sh(
                        script: "curl -s -u sqp_79c471675d6cfe216eaff5992e71ee594149116f: '${SONAR_HOST}/api/qualitygates/project_status?projectKey=${SONAR_PROJECT_KEY}' | python3 -c \"import sys, json; print(json.load(sys.stdin)['projectStatus']['status'])\"",
                        returnStdout: true
                    ).trim()
                    echo "Quality Gate Status: ${status}"
                    if (status == 'ERROR' || status == 'FAILED') {
                        error "Pipeline aborted: SonarQube Quality Gate FAILED!"
                    }
                }
            }
        }
        stage('Docker Build & Deploy') {
            steps {
                sh """
                docker build -t ${IMAGE_NAME}:latest .
                docker rm -f ${CONTAINER_NAME} || true
                docker run -d --name ${CONTAINER_NAME} --restart unless-stopped -p 8082:80 ${IMAGE_NAME}:latest
                """
            }
        }
    }
}
