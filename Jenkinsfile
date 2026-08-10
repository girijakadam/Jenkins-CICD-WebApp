pipeline {
    agent any

    environment {
        DEPLOY_DIR = 'C:\\inetpub\\wwwroot'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
            }
        }

        stage('Build') {
            steps {
                echo 'Build Step: Checking web application files...'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing web application...'
                bat 'if exist index.html (echo index.html found successfully) else (exit /b 1)'
                bat 'if exist style.css (echo style.css found successfully) else (exit /b 1)'
                bat 'if exist script.js (echo script.js found successfully) else (exit /b 1)'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying web application to IIS...'

                bat 'if not exist "%DEPLOY_DIR%" mkdir "%DEPLOY_DIR%"'

                bat 'copy /Y index.html "%DEPLOY_DIR%\\"'
                bat 'copy /Y style.css "%DEPLOY_DIR%\\"'
                bat 'copy /Y script.js "%DEPLOY_DIR%\\"'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
            echo 'Visit http://localhost/index.html'
        }

        failure {
            echo 'Pipeline failed! Check the console output.'
        }
    }
}