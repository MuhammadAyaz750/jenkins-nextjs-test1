pipeline {
    agent any

    environment {
        VERCEL-TOKEN = credentials('vercel_token')
    }

    stages {
        stage('Install') {
            steps{
                bat 'npm install'
            }
        }
         stage('Test') {
            steps{
                echo 'No testing'
            }
        }
         stage('Build') {
            steps{
                bat 'npm run build'
            }
        }
         stage('Deploy') {
            steps{
                bat 'npm vercel --prod --yes
                --token=%VERCEL-TOKEN%'
            }
        }
    }
}