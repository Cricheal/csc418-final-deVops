
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Getting project code'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project'
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the project'
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging the project'
                sh 'mvn package -DskipTests'
            }
        }
    }
}
