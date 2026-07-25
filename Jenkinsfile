pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker compose config'
                    } else {
                        bat 'docker compose config'
                    }
                }
            }
        }

        stage('Build') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker compose build'
                    } else {
                        bat 'docker compose build'
                    }
                }
            }
        }

        stage('Deploy and Test') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker compose up -d'
                    } else {
                        bat 'docker compose up -d'
                    }

                    retry(12) {
                        sleep time: 5, unit: 'SECONDS'

                        if (isUnix()) {
                            sh 'curl --fail --silent http://localhost:3000/'
                        } else {
                            powershell '''
                                $response = Invoke-WebRequest `
                                    -Uri "http://localhost:3000/" `
                                    -UseBasicParsing

                                if ($response.StatusCode -ne 200) {
                                    throw "Application health check failed."
                                }
                            '''
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                if (isUnix()) {
                    sh 'docker compose ps'
                } else {
                    bat 'docker compose ps'
                }
            }
        }
    }
}
