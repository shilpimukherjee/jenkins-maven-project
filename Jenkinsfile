pipeline {
    agent any
    stages {
        stage('Complile and clean') {
            steps {
                sh "echo This is my feature2 branch"
                sh "mvn clean compile"
            }
        }
        stage('Test') {
            steps {
                sh "mvn test"
            }
        }
        stage('Package') {
            steps {
                sh "mvn package"
            }
        }
    }
}
