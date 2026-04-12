pipeline {
    agent any 
    tools {
        maven 'Maven' // Matches your configured tool name
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/CyberBrain18/MyMavenGuavaApp.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package' // Compiles Guava dependencies
            }
        }
        stage('Test') {
            steps {
                sh 'mvn test' // Runs unit tests
            }
        }
        stage('Run App') {
            steps {
                // Ensure the JAR name matches your pom.xml artifactId
                sh 'mvn exec:java -Dexec.mainClass="com.example.App"'
            }
        }
    }
    post {
        success {
            echo 'Guava App Pipeline Successful!'
        }
        failure {
            echo 'Pipeline Failed. Check logs.'
        }
    }
}
