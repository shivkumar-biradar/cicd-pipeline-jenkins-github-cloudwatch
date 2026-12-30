pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading project from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Python dependencies'
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
                bat 'python -m pytest'
            }
        }

        stage('Build Complete') {
            steps {
                echo 'Application build and testing completed successfully'
            }
        }
    }
}