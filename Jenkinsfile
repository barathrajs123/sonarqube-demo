pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Sakthi5577/SakthiRTN-Timbers.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=task1 \
                            -Dsonar.sources=src \
                            -Dsonar.exclusions=node_modules/**,dist/**
                        """
                    }
                }
            }
        }
    }
}
