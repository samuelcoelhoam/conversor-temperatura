pipeline {
    agent any

    environment {
        // O Jenkins instalado via brew roda com PATH mínimo; o docker fica em /opt/homebrew/bin
        PATH = "/opt/homebrew/bin:${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        // Container 1: só compila
        stage('Build (container)') {
            steps {
                sh 'docker compose -f docker-compose.build.yml run --rm build'
            }
        }

        // Container 2: só testa, sobre os binários gerados pelo build
        stage('Test (container)') {
            steps {
                sh 'docker compose -f docker-compose.test.yml run --rm test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }
    }

    post {
        always {
            sh 'docker compose -f docker-compose.build.yml down --remove-orphans || true'
            sh 'docker compose -f docker-compose.test.yml down --remove-orphans || true'
        }
    }
}
