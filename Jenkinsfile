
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
                bat '"C:\\Users\\Mini Hp\\AppData\\Local\\Programs\\Python\\Python310\\python.exe" -m pip install -r requirements.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
                bat '"C:\\Users\\Mini Hp\\AppData\\Local\\Programs\\Python\\Python310\\python.exe" -m pytest'
            }
        }

        stage('Deploy to EC2') {
            steps {
                withCredentials([file(credentialsId: 'ec2-ssh-key', variable: 'SSH_KEY')]) {
                    bat '''
                    icacls "%SSH_KEY%" /inheritance:r
                    icacls "%SSH_KEY%" /grant:r "SYSTEM:(R)" "Administrators:(R)"
                    "C:\\Windows\\System32\\OpenSSH\\ssh.exe" -i "%SSH_KEY%" -o StrictHostKeyChecking=no ec2-user@18.145.117.64 "cd /home/ec2-user/cicd-pipeline-jenkins-github-cloudwatch && git fetch origin && git reset --hard origin/main && sudo systemctl restart flaskapp"
                    '''
                }
            }
        }

        stage('Build Complete') {
            steps {
                echo 'Application deployment completed successfully'
            }
        }
    }
}
