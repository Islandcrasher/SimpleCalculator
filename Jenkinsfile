
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven'
    }



    stages {

        stage('Clone Repository') {
            steps {
                echo 'Cloning the GitHub repository...'
                checkout scm
            }
        }


        stage('Build Project') {
            steps {
                echo 'Building the calculator project...'
                bat 'mvn clean compile'
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo 'Running JUnit tests...'
                bat 'mvn test'
            }
        }

        stage('Publish Test Results') {
            steps {
                junit 'target/surefire-reports/*.xml'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: All stages completed successfully!'
        }

        failure {
            echo 'FAILURE: Please check the Jenkins console output.'
        }
    }
}
