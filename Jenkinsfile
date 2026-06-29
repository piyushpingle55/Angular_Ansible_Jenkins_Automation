pipeline {
    agent any
    stages {
        stage('Checkout Code') {
            steps {
                git(
                    branch: 'main',
                    credentialsId: 'github-token',
                    url:'https://github.com/piyushpingle55/Angular_Ansible_Jenkins_Automation.git'
                )
            }
        }
        stage('Install Dependencies') {
            steps {

                bat 'npm install'
            }
        }
        stage('Angular Build') {

            steps {
                bat 'npm run build'
            }
        }
    }
}