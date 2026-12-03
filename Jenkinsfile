pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: kaniko
    image: gcr.io/kaniko-project/executor:debug
    command: ["/busybox/cat"]
    tty: true
'''
        }
    }

    environment {
        REGISTRY = '42.96.2.233:30002'
        FE_IMAGE = "${REGISTRY}/repair_shop_management/repairshop-frontend"
        VERSION  = "v5.0.${BUILD_NUMBER}"
    }

    stages {
        stage('Build & Push frontend') {
            steps {
                container('kaniko') {
                    withCredentials([usernamePassword(credentialsId: 'harbor-cred',
                                                      usernameVariable: 'REG_USER',
                                                      passwordVariable: 'REG_PASS')]) {
                        sh '''
                            DATE=$(date +%d%m%Y)
                            HASH=$(echo "$GIT_COMMIT" | cut -c1-7)
                            TAG="${DATE}_${HASH}_${VERSION}"
                            AUTH=$(printf "%s:%s" "$REG_USER" "$REG_PASS" | base64 | tr -d '\n')
                            echo "{\\"auths\\":{\\"$REGISTRY\\":{\\"auth\\":\\"$AUTH\\"}}}" > /kaniko/.docker/config.json
                            /kaniko/executor \
                              --context "$WORKSPACE/repair-shop-frontend" \
                              --dockerfile Dockerfile \
                              --destination "$FE_IMAGE:$TAG" \
                              --insecure --skip-tls-verify
                        '''
                    }
                }
            }
        }
    }
}
