
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/barathrajs123/sonarqube-demo.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarQube Scanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=sample1 \
                            -Dsonar.sources=src \
                            -Dsonar.exclusions=node_modules/**,dist/**
                        """
                    }
                }
            }
        }
    }
}
