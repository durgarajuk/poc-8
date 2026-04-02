pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-python-app .'
            }
        }
        stage('Deploy with Ansible') {
            steps {
                // This runs the Ansible playbook to deploy the container
                sh 'ansible-playbook deploy.yml'
            }
        }
    }
}