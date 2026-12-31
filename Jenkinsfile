pipeline {
    agent any

    triggers {
        githubPush()
    }

    environment {
        AWS_REGION      = 'us-east-1'
        ECR_REPO        = 'flask-mongo-app'
        APP_DIR         = '/home/ubuntu/app'
        NOTIFY_EMAIL    = 'vaka.srilekha@gmail.com'

        CRED_ACCOUNT_ID = 'srilekha-aws-account-id'
        CRED_AWS_ECR    = 'srilekha-aws-ecr-creds'
        CRED_EC2_KEY    = 'srilekha-ec2-ssh-key'
        CRED_EC2_HOST   = 'srilekha-ec2-host'
        CRED_HEALTH_URL = 'srilekha-ec2-health-url'
        CRED_MONGO_URI  = 'srilekha-mongo-uri-prod'
        CRED_MONGO_USER = 'srilekha-mongo-root-user'
        CRED_MONGO_PASS = 'srilekha-mongo-root-pass'
        CRED_FLASK_KEY  = 'srilekha-flask-secret-key'
    }

    stages {
        stage('Checkout') {
            steps {
                script { env.CURRENT_STAGE = 'Checkout' }
                checkout scm
                script {
                    env.GIT_SHA       = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.DEPLOY_BRANCH = sh(script: 'git rev-parse --abbrev-ref HEAD', returnStdout: true).trim()
                    if (env.DEPLOY_BRANCH == 'HEAD') {
                        env.DEPLOY_BRANCH = env.BRANCH_NAME ?: 'main'
                    }
                    withCredentials([string(credentialsId: CRED_ACCOUNT_ID, variable: 'SECRET_AWS_ACCOUNT_ID')]) {
                        env.ECR_REGISTRY = SECRET_AWS_ACCOUNT_ID + '.dkr.ecr.' + AWS_REGION + '.amazonaws.com'
                        env.IMAGE_TAG    = env.GIT_SHA
                        env.IMAGE_URI    = env.ECR_REGISTRY + '/' + ECR_REPO + ':' + env.IMAGE_TAG
                    }
                }
            }
        }

        stage('Test (pytest)') {
            steps {
                script { env.CURRENT_STAGE = 'Test (pytest)' }
                sh '''
                    NET_NAME="ci-test-net-${BUILD_NUMBER}"
                    MONGO_NAME="ci-test-mongo-${BUILD_NUMBER}"
                    docker network create "$NET_NAME"
                    docker run -d --name "$MONGO_NAME" --network "$NET_NAME" mongo:6
                    sleep 5
                    set +e
                    docker run --rm \
                      --network "$NET_NAME" \
                      -v "$PWD":/app \
                      -w /app \
                      -e MONGO_URI="mongodb://${MONGO_NAME}:27017/testdb" \
                      -e SECRET_KEY="ci-test-key" \
                      python:3.10-slim \
                      sh -c "pip install --no-cache-dir -r requirements.txt pytest && pytest -v"
                    TEST_EXIT=$?
                    set -e
                    docker rm -f "$MONGO_NAME" || true
                    docker network rm "$NET_NAME" || true
                    exit $TEST_EXIT
                '''
            }
        }

        stage('Build & Tag Image') {
            steps {
                script { env.CURRENT_STAGE = 'Build & Tag Image' }
                sh '''
                    docker build -t "$IMAGE_URI" .
                '''
            }
        }

        stage('Push to Amazon ECR') {
            steps {
                script { env.CURRENT_STAGE = 'Push to Amazon ECR' }
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: CRED_AWS_ECR]]) {
                    sh '''
                        aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$ECR_REGISTRY"
                        docker push "$IMAGE_URI"
                    '''
                }
            }
        }

        stage('Deploy to EC2 via SSH') {
            when {
                expression { return env.DEPLOY_BRANCH == 'main' }
            }
            steps {
                script { env.CURRENT_STAGE = 'Deploy to EC2 via SSH' }
                withCredentials([
                    string(credentialsId: CRED_EC2_HOST, variable: 'SECRET_EC2_HOST'),
                    string(credentialsId: CRED_MONGO_URI, variable: 'SECRET_MONGO_URI'),
                    string(credentialsId: CRED_MONGO_USER, variable: 'SECRET_MONGO_USER'),
                    string(credentialsId: CRED_MONGO_PASS, variable: 'SECRET_MONGO_PASS'),
                    string(credentialsId: CRED_FLASK_KEY, variable: 'SECRET_FLASK_KEY')
                ]) {
                    script { env.TARGET_EC2 = SECRET_EC2_HOST }
                    sshagent([CRED_EC2_KEY]) {
                        sh '''
                            scp -r -o StrictHostKeyChecking=no -o ConnectTimeout=15 docker-compose.yml nginx "$SECRET_EC2_HOST:$APP_DIR/"
                            ssh -o StrictHostKeyChecking=no -o ConnectTimeout=15 "$SECRET_EC2_HOST" "
                                cd '$APP_DIR' &&
                                printf '%s\\n' \
                                  'MONGO_INITDB_ROOT_USERNAME=$SECRET_MONGO_USER' \
                                  'MONGO_INITDB_ROOT_PASSWORD=$SECRET_MONGO_PASS' \
                                  'MONGO_URI=$SECRET_MONGO_URI' \
                                  'SECRET_KEY=$SECRET_FLASK_KEY' \
                                  'IMAGE_URI=$IMAGE_URI' > .env.prod &&
                                chmod 600 .env.prod &&
                                aws ecr get-login-password --region '$AWS_REGION' | docker login --username AWS --password-stdin '$ECR_REGISTRY' &&
                                docker compose --env-file .env.prod pull web &&
                                docker compose --env-file .env.prod up -d --remove-orphans &&
                                docker image prune -f
                            "
                        '''
                    }
                }
            }
        }

        stage('Health Check over TLS') {
            when {
                expression { return env.DEPLOY_BRANCH == 'main' }
            }
            steps {
                script { env.CURRENT_STAGE = 'Health Check over TLS' }
                withCredentials([string(credentialsId: CRED_HEALTH_URL, variable: 'SECRET_HEALTH_URL')]) {
                    script { env.TARGET_URL = SECRET_HEALTH_URL }
                    sh '''
                        echo "Polling $SECRET_HEALTH_URL..."
                        for i in $(seq 1 12); do
                            STATUS=$(curl -s -L -o /dev/null -w "%{http_code}" "$SECRET_HEALTH_URL" || true)
                            if [ "$STATUS" -eq 200 ]; then
                                echo "Deployment verified: $SECRET_HEALTH_URL returned HTTP 200!"
                                exit 0
                            fi
                            echo "Attempt $i/12: HTTP $STATUS — retrying in 5s..."
                            sleep 5
                        done
                        echo "Health check failed after 60s."
                        exit 1
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker rmi "$IMAGE_URI" || true'
        }
        success {
            script {
                try {
                    mail(
                        to: NOTIFY_EMAIL,
                        subject: '[SUCCESS] Deployed ' + ECR_REPO + ' (' + env.IMAGE_TAG + ') on ' + env.DEPLOY_BRANCH,
                        body: [
                            'DEPLOYMENT SUCCEEDED',
                            '',
                            '- Outcome: SUCCESS',
                            '- Git Branch: ' + env.DEPLOY_BRANCH,
                            '- Git Commit SHA: ' + env.GIT_SHA,
                            '- ECR Image Tag: ' + ECR_REPO + ':' + env.IMAGE_TAG,
                            '- EC2 Target Updated: ' + (env.TARGET_EC2 ?: 'N/A') + ' (' + (env.TARGET_URL ?: 'N/A') + ')',
                            '- Pipeline Run: ' + env.BUILD_URL
                        ].join('\n')
                    )
                } catch (Exception e) {
                    echo "Email notification skipped (SMTP timeout on Jenkins server): ${e.message}"
                }
            }
        }
        failure {
            script {
                if (env.CURRENT_STAGE in ['Deploy to EC2 via SSH', 'Health Check over TLS']) {
                    withCredentials([string(credentialsId: CRED_EC2_HOST, variable: 'SECRET_EC2_HOST')]) {
                        sshagent([CRED_EC2_KEY]) {
                            sh 'ssh -o StrictHostKeyChecking=no -o ConnectTimeout=15 "$SECRET_EC2_HOST" "cd \'$APP_DIR\' && docker compose --env-file .env.prod logs --tail=40 web nginx" || true'
                        }
                    }
                }
                try {
                    mail(
                        to: NOTIFY_EMAIL,
                        subject: "[FAILURE] Pipeline Failed at Stage '" + env.CURRENT_STAGE + "' (" + (env.DEPLOY_BRANCH ?: 'Unknown') + ' @ ' + (env.GIT_SHA ?: 'N/A') + ')',
                        body: [
                            'DEPLOYMENT FAILED',
                            '',
                            '- Outcome: FAILURE',
                            '- Failed Stage: ' + env.CURRENT_STAGE,
                            '- Git Branch: ' + (env.DEPLOY_BRANCH ?: 'Unknown'),
                            '- Git Commit SHA: ' + (env.GIT_SHA ?: 'Unknown'),
                            '- Console Logs (Investigate Here): ' + env.BUILD_URL + 'console'
                        ].join('\n')
                    )
                } catch (Exception e) {
                    echo "Failure email notification skipped (SMTP timeout on Jenkins server): ${e.message}"
                }
            }
        }
    }
}
