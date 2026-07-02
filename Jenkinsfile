pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                    url: https://github.com/jainisaiharsha-svg/23MIS7153-DevOps-project.git
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t tourism-site .'
            }
        }

        stage('Verify Container') {
            steps {
                bat 'docker ps'
            }
        }
    }
}