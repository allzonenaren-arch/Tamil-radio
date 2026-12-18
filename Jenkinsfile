
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading Tamil Radio from GitHub'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'python --version'
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Build and Validate') {
            steps {
                bat 'python -m py_compile app.py'
                echo 'Tamil Radio Python validation successful'
            }
        }

        stage('Deploy and Run') {
            steps {
                powershell '''
                    $existing = Get-NetTCPConnection `
                        -LocalPort 5000 `
                        -State Listen `
                        -ErrorAction SilentlyContinue

                    if ($existing) {
                        throw "Port 5000 is already in use. Stop the existing application first."
                    }

                    $python = (Get-Command python).Source

                    Start-Process -FilePath $python `
                        -ArgumentList "app.py" `
                        -WorkingDirectory "$env:WORKSPACE" `
                        -RedirectStandardOutput "$env:WORKSPACE\\radio.log" `
                        -RedirectStandardError "$env:WORKSPACE\\radio-error.log"

                    $ready = $false

                    for ($i = 0; $i -lt 20; $i++) {
                        Start-Sleep -Seconds 2

                        try {
                            $response = Invoke-WebRequest `
                                -Uri "http://127.0.0.1:5000" `
                                -TimeoutSec 3

                            if ($response.StatusCode -eq 200) {
                                $ready = $true
                                break
                            }
                        }
                        catch {}
                    }

                    if (-not $ready) {
                        Get-Content "$env:WORKSPACE\\radio-error.log" `
                            -ErrorAction SilentlyContinue
                        throw "Tamil Radio application failed to start."
                    }

                    Write-Output "Tamil Radio is running successfully!"
                '''
            }
        }
    }

    post {
        success {
            echo 'Tamil Radio Jenkins Deployment SUCCESS!'
        }
        failure {
            echo 'Tamil Radio Jenkins Deployment FAILED!'
        }
    }
}
