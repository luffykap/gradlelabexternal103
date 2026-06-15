pipeline {
    agent any

    tools {
        jdk 'jdk'
        gradle 'gradle'
    }

    stages {

        stage('Build') {
            steps {
                sh 'gradle build'
            }
        }

        stage('Test') {
            steps {
                sh 'gradle test'
            }
        }

        stage('Package') {
            steps {
                sh 'gradle assemble'
            }
        }

        stage('Run') {
            steps {
                sh 'gradle run'
            }
        }
    }

    post {
        success {
            echo 'Build Successful'
        }
        failure {
            echo 'Build Failed'
        }
    }
}
