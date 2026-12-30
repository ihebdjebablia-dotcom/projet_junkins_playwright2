pipeline {
    agent {
        docker {
            image 'mcr.microsoft.com/playwright:v1.66.1-noble'
            args '-u root --entrypoint='
        }
    }

    stages {
        

        stage('installer les dependances'){
            steps{
                sh "npx install"
            }
        }

        stage('lancer le test'){
            steps{
                sh "npx playwright test"
            }
        }
    }
}