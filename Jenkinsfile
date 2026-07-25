pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    environment {
        DOCKER_IMAGE = 'malinthamaduranga/gscomp291-app'
        DOCKERHUB_CREDENTIALS_ID = 'dockerhub-credentials'
    }

    stages {
        stage('Pull Git Repository') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            docker build \
                                --tag ${DOCKER_IMAGE}:${BUILD_NUMBER} \
                                --tag ${DOCKER_IMAGE}:latest \
                                ./app
                        '''
                    } else {
                        bat '''
                            docker build ^
                                --tag %DOCKER_IMAGE%:%BUILD_NUMBER% ^
                                --tag %DOCKER_IMAGE%:latest ^
                                ./app
                        '''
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
