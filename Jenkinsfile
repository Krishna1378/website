pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/Krishna1378/website.git'
            }
        }

        stage('Build') {
            steps {
                bat 'echo Build successful'
            }
        }
    }
}