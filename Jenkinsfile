pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    environment {
        DOCKER_IMAGE = 'malinthamaduranga/gscomp291-app'
        DOCKERHUB_CREDENTIALS_ID = 'dockerhub-credentials'
        SONARQUBE_SERVER = 'SonarQube'
        SONAR_SCANNER_TOOL = 'SonarScanner'
        SONAR_PROJECT_KEY = 'GSCOMP291'
    }

    stages {
        stage('Pull Git Repository') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Images') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            docker pull mysql:8.0
                            docker build \
                                --tag ${DOCKER_IMAGE}:${BUILD_NUMBER} \
                                --tag ${DOCKER_IMAGE}:latest \
                                ./app
                        '''
                    } else {
                        bat '''
                            docker pull mysql:8.0
                            docker build ^
                                --tag %DOCKER_IMAGE%:%BUILD_NUMBER% ^
                                --tag %DOCKER_IMAGE%:latest ^
                                ./app
                        '''
                    }
                }
            }
        }

        stage('SonarQube and Test') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'docker run --rm ${DOCKER_IMAGE}:${BUILD_NUMBER} node --check index.js'
                    } else {
                        bat 'docker run --rm %DOCKER_IMAGE%:%BUILD_NUMBER% node --check index.js'
                    }

                    def scannerHome = tool env.SONAR_SCANNER_TOOL

                    withSonarQubeEnv(env.SONARQUBE_SERVER) {
                        if (isUnix()) {
                            sh """
                                '${scannerHome}/bin/sonar-scanner' \
                                    -Dsonar.projectKey=${env.SONAR_PROJECT_KEY} \
                                    -Dsonar.projectName=GSCOMP291 \
                                    -Dsonar.sources=app \
                                    -Dsonar.exclusions=app/node_modules/**
                            """
                        } else {
                            bat """
                                "${scannerHome}\\bin\\sonar-scanner.bat" ^
                                    -Dsonar.projectKey=${env.SONAR_PROJECT_KEY} ^
                                    -Dsonar.projectName=GSCOMP291 ^
                                    -Dsonar.sources=app ^
                                    -Dsonar.exclusions=app/node_modules/**
                            """
                        }
                    }

                    timeout(time: 5, unit: 'MINUTES') {
                        waitForQualityGate abortPipeline: true
                    }
                }
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: env.DOCKERHUB_CREDENTIALS_ID,
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    script {
                        try {
                            if (isUnix()) {
                                sh '''
                                    printf '%s' "${DOCKERHUB_TOKEN}" |
                                        docker login \
                                            --username "${DOCKERHUB_USERNAME}" \
                                            --password-stdin
                                    docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                                    docker push ${DOCKER_IMAGE}:latest
                                '''
                            } else {
                                powershell '''
                                    $env:DOCKERHUB_TOKEN |
                                        docker login `
                                            --username $env:DOCKERHUB_USERNAME `
                                            --password-stdin

                                    if ($LASTEXITCODE -ne 0) {
                                        exit $LASTEXITCODE
                                    }

                                    docker push "$env:DOCKER_IMAGE`:$env:BUILD_NUMBER"

                                    if ($LASTEXITCODE -ne 0) {
                                        exit $LASTEXITCODE
                                    }

                                    docker push "$env:DOCKER_IMAGE`:latest"

                                    if ($LASTEXITCODE -ne 0) {
                                        exit $LASTEXITCODE
                                    }
                                '''
                            }
                        } finally {
                            if (isUnix()) {
                                sh 'docker logout'
                            } else {
                                bat 'docker logout'
                            }
                        }
                    }
                }
            }
        }
    }
}
