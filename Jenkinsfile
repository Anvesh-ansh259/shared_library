@Library('shared_library') _

pipeline {
    agent any
    stages {
        stage('Welcome') {
            steps {
                script {
                    hello('Linux')
                }
            }
        }
        stage('Build') {
            steps {
                script {
                    buildapp()
                }
            }
        }
        stage('Deploy') {
            steps {
                script {
                    deployapp()
                }
            }
        }
    }
}
