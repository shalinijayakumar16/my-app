pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building application...'
                bat 'echo Build step running'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                bat 'echo Tests executed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                echo 'Deployment Successful!'
            }
        }
    }
}
