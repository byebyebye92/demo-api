pipeline {
    agent any

    environment {
        // registre local pour le TP (localhost:5000), à remplacer par docker.io pour Docker Hub
        REGISTRY   = 'localhost:5000'
        IMAGE_NAME = "${REGISTRY}/szeh1/demo-api"
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '15'))
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    def scmVars = checkout scm
                    env.GIT_COMMIT = scmVars.GIT_COMMIT
                    env.IMAGE_TAG  = "${env.BUILD_NUMBER}-${scmVars.GIT_COMMIT.take(7)}"
                }
                echo "Image qui va etre construite : ${IMAGE_NAME}:${IMAGE_TAG}"
            }
        }

        stage('Install & Lint') {
            agent {
                docker {
                    image 'node:22-alpine'
                    reuseNode true
                    args '-e npm_config_cache=/tmp/.npm'
                }
            }
            steps {
                sh 'npm ci'
                sh 'npm run lint'
            }
        }

        stage('Tests') {
            agent {
                docker {
                    image 'node:22-alpine'
                    reuseNode true
                    args '-e npm_config_cache=/tmp/.npm'
                }
            }
            environment {
                JEST_JUNIT_OUTPUT_DIR = 'reports'
                JEST_JUNIT_OUTPUT_NAME = 'junit.xml'
            }
            steps {
                sh 'npm test -- --reporters=default --reporters=jest-junit'
            }
            post {
                always {
                    junit allowEmptyResults: false, testResults: 'reports/*.xml'
                }
            }
        }

        stage('Build image') {
            steps {
                sh 'docker build -t "$IMAGE_NAME:$IMAGE_TAG" .'
            }
        }

        stage('Scan sécurité') {
            steps {
                sh '''
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock \
                      -v trivy-cache:/root/.cache/ \
                      aquasec/trivy:latest image \
                      --exit-code 1 --severity CRITICAL --no-progress \
                      "$IMAGE_NAME:$IMAGE_TAG"
                '''
            }
        }

        stage('Push') {
            when { branch 'main' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login "$REGISTRY" -u "$REG_USER" --password-stdin
                        docker push "$IMAGE_NAME:$IMAGE_TAG"
                        docker tag "$IMAGE_NAME:$IMAGE_TAG" "$IMAGE_NAME:latest"
                        docker push "$IMAGE_NAME:latest"
                    '''
                }
            }
        }

        stage('Déploiement recette') {
            when { branch 'main' }
            steps {
                sh '''
                    docker rm -f demo-api-recette || true
                    docker run -d --name demo-api-recette \
                      -p 3001:3000 \
                      -e APP_VERSION="$IMAGE_TAG" \
                      --restart unless-stopped \
                      "$IMAGE_NAME:$IMAGE_TAG"
                '''
            }
        }

        stage('Smoke test') {
            when { branch 'main' }
            steps {
                retry(5) {
                    sleep time: 3, unit: 'SECONDS'
                    sh 'docker exec demo-api-recette wget -qO- http://localhost:3000/health'
                }
            }
        }

        stage('Validation production') {
            when { branch 'main' }
            steps {
                input message: "Déployer ${IMAGE_TAG} en production ?", ok: 'Go prod'
                echo "Deploiement en production de ${IMAGE_NAME}:${IMAGE_TAG} (simulé)"
            }
        }
    }

    post {
        always {
            sh 'docker logout "$REGISTRY" || true'
            cleanWs()
        }
        success {
            echo "SUCCES : ${env.JOB_NAME} #${env.BUILD_NUMBER} OK (image ${env.IMAGE_TAG})"
        }
        failure {
            echo "ECHEC : ${env.JOB_NAME} #${env.BUILD_NUMBER} a echoue, voir ${env.BUILD_URL}console"
        }
    }
}
