pipeline {
    agent any

    parameters {
    choice(
        name: 'ENVIRONMENT',
        choices: ['DEV', 'TEST', 'PROD'],
        description: 'Select deployment environment'
    )

    string(
        name: 'APP_VERSION',
        defaultValue: '1.0',
        description: 'Enter application version'
    )
}

    tools {
        maven 'Maven-3.10.3'
    }

    stages {

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
                junit 'target/surefire-reports/*.xml'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package -DskipTests'
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Show Environment') {
            steps {
                echo "Selected environment: ${params.ENVIRONMENT}"
        echo "Application version: ${params.APP_VERSION}"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check the logs.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
