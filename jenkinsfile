pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Build Stage Started'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing HTML File Exists'
                bat 'if exist index.html (echo Test Passed) else (exit 1)'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Building Docker Image'
                bat 'docker build -t html-demo .'

                echo 'Running Docker Container'
                bat 'docker rm -f html-demo-container || exit 0'
                bat 'docker run -d --name html-demo-container -p 8081:80 html-demo'
            }
        }
    }
}