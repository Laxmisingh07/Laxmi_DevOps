pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                echo "Downloading source code from GitHub..."
                checkout scm
            }
        }

        stage('Show Files') {
            steps {
                sh 'pwd'
                sh 'ls -la'
            }
        }

    }

    post {
        success {
            echo 'Repository downloaded successfully!'
        }
    }
}
