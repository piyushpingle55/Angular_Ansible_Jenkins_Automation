pipeline {
    agent any
    tools {
        nodejs 'node22'
    }
    stages {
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