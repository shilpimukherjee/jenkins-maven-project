pipeline {
    agent any
    stages {
        stage('Compile and Clean') {
            steps {
                sh "mvn clean compile"
            }
        }
        stage('Test') {
            steps {
                sh "mvn test site"
            }
              post { 
                always { 
                   junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml' 
        }
    }
        }
        stage('Package') {
            steps {
                sh "mvn package"
            }
        }
		
		
        stage('Build Docker image'){
            steps {
                sh 'docker build -t shilpidoc/docker_jenkins_pipeline:${BUILD_NUMBER} .'
            }
        }
		
        stage('Docker Login'){
            
            steps {
                   withCredentials(
                   [usernamePassword(
                       credentialsId:"dockerHubCreds",
                       passwordVariable:"dockerHubPass",
                       usernameVariable:"dockerHubUser"
                       )
                       ] 
                    ) 
				    {
					sh "docker login -u ${env.dockerHubUser} -p ${env.dockerHubPass}"
                    }                
        }
	}		

        stage('Docker Push'){
            steps {
                sh 'docker push shilpidoc/docker_jenkins_pipeline:${BUILD_NUMBER}'
            }
        }		
		
        stage('Docker deploy'){
            steps {
                sh 'docker run -itd -p 8081:8080 shilpidoc/docker_jenkins_pipeline:0.0.5'
            }
        }		
		
        stage('archiving') {
            steps {
                archiveArtifacts "**/target/*.jar"
            }
        }
    }
}
