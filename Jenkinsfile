pipeline {
    agent any

    tools {
        maven 'maven'
    }

    stages {
        stage('Check Maven Version') {
            steps {
                sh 'mvn -v'
            }
        }

        stage('Clean Maven Project') {
            steps {
                sh 'mvn clean'
            }
        }

        stage('Compile Maven Project') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('Package Maven Project') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Run Project') {
            steps {
                sh 'java -cp target/helloworld-1.0.jar helloworld'
            }
        }
    }
}