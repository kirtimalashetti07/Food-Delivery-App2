
pipeline {
    agent any

    environment {
        STAGING_DIR = 'C:\\Jenkins\\staging\\Food-Delivery-App'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code retrieved from GitHub'
            }
        }

        stage('Validation') {
            steps {
                powershell '''
                    if (!(Test-Path "index.html")) {
                        throw "index.html not found"
                    }
                    Write-Host "Validation successful"
                '''
            }
        }

        stage('Build and Package') {
            steps {
                powershell '''
                    Compress-Archive -Path index.html `
                    -DestinationPath food-delivery.zip -Force
                '''
            }
        }

        stage('Deploy to Staging') {
            steps {
                powershell '''
                    New-Item -ItemType Directory `
                    -Path $env:STAGING_DIR -Force | Out-Null

                    Expand-Archive -Path food-delivery.zip `
                    -DestinationPath $env:STAGING_DIR -Force
                '''
            }
        }

        stage('Smoke Testing') {
            steps {
                powershell '''
                    $app = Join-Path $env:STAGING_DIR "index.html"

                    if (!(Test-Path $app)) {
                        throw "Deployment failed"
                    }

                    Write-Host "Smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }
    }
}

