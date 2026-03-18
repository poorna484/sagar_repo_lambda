pipeline {
    agent any

    environment {
        FUNCTION_NAME = "my-lambda-function"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/poorna484/sagar_repo_lambda.git'
            }
        }

        stage('Zip') {
            steps {
                sh 'zip function.zip lambda_function.py'
            }
        }

        stage('Deploy to Lambda') {
            steps {
                sh '''
                aws lambda update-function-code \
                --function-name $FUNCTION_NAME \
                --zip-file fileb://function.zip
                '''
            }
        }
    }
}
