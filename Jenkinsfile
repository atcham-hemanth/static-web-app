pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        S3_BUCKET = 'YOUR-BUCKET-NAME'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/YOUR-USERNAME/static-web-app.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Static Application'

                sh '''
                    test -f index.html
                    test -f style.css
                    test -f script.js
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    aws s3 sync . s3://${S3_BUCKET}/ \
                    --delete \
                    --exclude ".git/*" \
                    --exclude "Jenkinsfile"
                '''
            }
        }
    }
}

