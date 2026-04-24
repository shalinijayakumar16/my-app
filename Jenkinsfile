pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                echo 'Cloning repository...'
                git 'https://github.com/shalinijayakumar16/my-app.git'
            }
        }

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
