pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-southeast-2'
        S3_BUCKET = 'demo-bucket-hemanth-827021007751-ap-southeast-2-an'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/atcham-hemanth/static-web-app.git'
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

                echo 'Build completed successfully'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    aws s3 sync . s3://${S3_BUCKET}/ \
                    --region ${AWS_REGION} \
                    --delete \
                    --exclude ".git/*" \
                    --exclude "Jenkinsfile"
                '''
            }
        }
    }
}
