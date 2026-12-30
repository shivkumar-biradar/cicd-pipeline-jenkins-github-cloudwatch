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
                bat '"C:\\Users\\Mini Hp\\AppData\\Local\\Programs\\Python\\Python310\\python.exe" -m pip install -r requirements.txt'            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
                bat '"C:\\Users\\Mini Hp\\AppData\\Local\\Programs\\Python\\Python310\\python.exe" -m pytest'
            }
        }

        stage('Build Complete') {
            steps {
                echo 'Application build and testing completed successfully'
            }
        }
    }
}