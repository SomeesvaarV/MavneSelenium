pipeline{
	agent any
	tools{
		maven 'Maven'
		jdk 'JDK'
	}
	stages{
		stage('Checkout'){
			steps{
				git branch:'main', url:'https://github.com/SomeesvaarV/MavneSelenium.git' 
			}
		}
		stage('Build'){
			steps{
				sh 'mvn clean package' 
			}
		}
		stage('test'){
			steps{
				sh 'mvn test' 
			}
		}
		stage('Run'){
			steps{
				sh 'java -jar target/MavenSeleniumApp-1.0-SNAPSHOT.jar' 
			}
		}
	}
	post{
		success{
			echo 'Build and Deployment Successful'
		}
		failure{
			echo 'Build Failure'
		}
	}
}
