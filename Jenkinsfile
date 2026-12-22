pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'python3 -m py_compile first.py'
            }
        }

        stage('Test') {
            steps {
                sh 'python3 -m py_compile first.py'
            }
        }

        stage('Execute') {
            steps {
                sh 'python3 first.py'
            }
        }
    }
}