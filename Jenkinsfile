pipeline {
    agent any
    stages {
        stage('Complile and clean') {
            steps {
                sh "mvn clean compile"
            }
        }
        stage('Test') {
            steps {
                sh "mvn test"
            }
              post { 
                always { 
                   junit allowEmptyResults: true, testResults: 'target/surfire-reports/*.xml' 
        }
    }
        }
        stage('Package') {
            steps {
                sh "mvn package"
            }
        }
        stage('archiving') {
            steps {
                archiveArtifacts "**/target/*.jar"
            }
        }
    }
}
