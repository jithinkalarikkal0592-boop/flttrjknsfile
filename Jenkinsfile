
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub checkout successful'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'flutter --version'
                bat 'flutter pub get'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'flutter test'
            }
        }

        stage('Build Verification') {
            steps {
                bat 'flutter build windows'
            }
        }
    }

    post {
        success {
            echo 'Flutter pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}