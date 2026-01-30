pipeline {
    agent any

    stages {
        stage('Привітання') {
            steps {
                sh 'echo "Стадія 1: Привіт!"'
                sh 'date'
            }
        }
        stage('Інформація') {
            steps {
                sh 'echo "Стадія 2: Директорія"'
                sh 'pwd'
                sh 'ls -la'
            }
        }
        stage('Завершення') {
            steps {
                sh 'echo "Готово!"'
                sh 'sleep 3'
            }
        }
    }
}
