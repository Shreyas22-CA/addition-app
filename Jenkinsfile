pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t addition-app .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh 'docker run --rm addition-app'
            }
        }
    }
}
