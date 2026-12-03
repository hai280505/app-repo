pipeline {
    agent any

    environment {
        REGISTRY = '42.96.2.233:30002'
        FE_IMAGE = "${REGISTRY}/repair_shop_management/repairshop-frontend"
        VERSION  = "v5.0.${BUILD_NUMBER}"
    }

    stages {
        stage('Check Docker') {
            steps { sh 'docker version' }
        }

        stage('Set image tag') {
            steps {
                script {
                    def date = sh(script: 'date +%d%m%Y', returnStdout: true).trim()
                    def hash = sh(script: 'git rev-parse --short=7 HEAD', returnStdout: true).trim()
                    env.FE_TAG = "${date}_${hash}_${env.VERSION}"
                    echo "Image tag: ${env.FE_TAG}"
                }
            }
        }

        stage('Build frontend') {
            steps {
                dir('repair-shop-frontend') {
                    sh 'docker build -t $FE_IMAGE:$FE_TAG .'
                }
            }
        }

        stage('Push frontend to Harbor') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'harbor-cred',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh 'echo "$REG_PASS" | docker login $REGISTRY -u "$REG_USER" --password-stdin'
                    sh 'docker push $FE_IMAGE:$FE_TAG'
                }
            }
        }
    }

    post {
        always { sh 'docker logout $REGISTRY' }
    }
}
