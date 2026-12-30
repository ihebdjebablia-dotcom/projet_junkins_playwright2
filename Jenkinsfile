pipeline {
    agent {
        docker {
            image 'playwright/chrome:playwright-1.55.0'
            args'-u root --entrypoint='
        }
    }

    stages {
        stage('verifier dependeance'){
            steps{
                sh "playwright --version"
            }
        }

        stage('installer les dependances'){
            steps{
                sh "npx install"
            }
        }

        stage('lancer le test'){
            steps{
                echo "npx playwright test"
            }
        }
    }
}