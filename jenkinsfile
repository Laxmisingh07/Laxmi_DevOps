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
                bat 'cd'
                bat 'dir'
            }
        }

    }

    post {
        success {
            echo 'Repository downloaded successfully!'
        }
    }
}
