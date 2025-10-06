pipeline {
    agent any

    environment {
        TF_VAR_key_name       = 'ec2-key'
    }

    stages {
        stage('Terraform Init') {
            steps {
                dir('terraform') {
                    sh 'terraform init'
                }
            }
        }

        stage('Terraform Apply') {
            steps {
                dir('terraform') {
                    sh 'terraform apply -auto-approve'
                }
            }
        }
    
        stage('Get EC2 IP') {
            steps {
                dir('terraform') {
                    script {
                        def ip = sh(script: "terraform output -raw ec2_public_ip", returnStdout: true).trim()
                        echo "EC2 Public IP: ${ip}"
                    }
                }
            }
        }
    }
}