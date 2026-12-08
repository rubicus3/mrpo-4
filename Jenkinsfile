pipeline {
    agent any
    environment {
        APP_NAME = 'jenkins-pipeline-demo'
    }
    stages {
        stage('Build') {
            steps {
                echo "Building ${env.APP_NAME}, build #${env.BUILD_NUMBER}..."
                sh 'ls -lh'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing...'
            }
        }
        stage('Deploy to Staging') {
            steps {
                sh 'chmod u+x deploy smoke-tests'
                sh './deploy staging'
                sh './smoke-tests'
            }
        }
        stage('Approval') {
            steps {
                input 'Deploy to production?'
            }
        }
        stage('Deploy to Production') {
            steps {
                sh './deploy production'
            }
        }
    }
    post {
        always {
            deleteDir()
        }
        success {
            echo 'Pipeline succeeded'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
