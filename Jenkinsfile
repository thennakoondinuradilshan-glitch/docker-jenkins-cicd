pipeline {
    agent any

    stages {
        stage('Checkout (CI)') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image (CI)') {
            steps {
                sh 'docker build -t docker-jenkins-cicd .'
            }
        }

        stage('Deploy Container (CD)') {
            steps {
                // කලින් run වෙමින් පවතින පැරණි container එකක් ඇත්නම් එය නවත්වා ඉවත් කිරීම
                sh 'docker stop flask-app || true'
                sh 'docker rm flask-app || true'
                
                // අලුත් Docker image එකෙන් container එකක් start කිරීම (Deploy)
                sh 'docker run -d --name flask-app -p 5000:5000 docker-jenkins-cicd'
            }
        }
    }
}
