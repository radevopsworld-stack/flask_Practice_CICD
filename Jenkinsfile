// CI/CD: GitHub push -> test -> Docker build -> ECR -> EC2 (SSH) -> health gate -> notification
// Secrets live ONLY in Jenkins Credentials (see README). Nothing sensitive is hardcoded here.

pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    // Fires when GitHub webhook (http://<jenkins>:8080/github-webhook/) is received
    triggers { githubPush() }

    environment {
        // ---- EDIT THESE (non-secret settings) ----
        AWS_REGION     = 'ap-south-1'
        AWS_ACCOUNT_ID = '507814113609'
        ECR_REPO       = 'flask-student-app'
        EC2_USER       = 'ec2-user'
        APP_PORT       = '5000'
        CONTAINER_NAME = 'flask-app'
        NOTIFY_EMAIL   = 'you@example.com'
        ENABLE_EMAIL   = 'false'   // set to 'true' once SMTP is configured in Jenkins
        // ---- derived ----
        ECR_REGISTRY   = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        // ---- Jenkins Credentials (secret text) ----
        EC2_HOST       = credentials('ec2-host')
        // ---- bookkeeping used by the notification ----
        CURRENT_STAGE  = 'checkout'
    }

    stages {

        stage('Checkout') {
            steps {
                script { env.CURRENT_STAGE = 'checkout' }
                checkout scm
                script {
                    env.GIT_SHA    = sh(returnStdout: true, script: 'git rev-parse --short=7 HEAD').trim()
                    env.GIT_FULL   = sh(returnStdout: true, script: 'git rev-parse HEAD').trim()
                    env.GIT_MSG    = sh(returnStdout: true, script: 'git log -1 --pretty=%s').trim()
                    env.GIT_AUTHOR = sh(returnStdout: true, script: 'git log -1 --pretty=%an').trim()
                    env.BRANCH     = (env.GIT_BRANCH ?: 'main').replaceFirst('^origin/', '')
                    env.IMAGE_TAG  = env.GIT_SHA
                    env.IMAGE      = "${env.ECR_REGISTRY}/${env.ECR_REPO}:${env.IMAGE_TAG}"
                }
                echo "Commit ${env.GIT_SHA} on ${env.BRANCH} -> ${env.IMAGE}"
            }
        }

        stage('Install') {
            steps {
                script { env.CURRENT_STAGE = 'install' }
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                script { env.CURRENT_STAGE = 'test' }
                // throw-away MongoDB for the pytest suite; pipeline stops here if any test fails
                sh '''
                    docker rm -f mongo-test-$BUILD_NUMBER >/dev/null 2>&1 || true
                    docker run -d --name mongo-test-$BUILD_NUMBER -p 127.0.0.1:27017:27017 mongo:6
                    for i in $(seq 1 30); do
                        docker exec mongo-test-$BUILD_NUMBER mongosh --quiet --eval "db.runCommand({ping:1})" >/dev/null 2>&1 && break
                        sleep 2
                    done
                    . .venv/bin/activate
                    MONGO_URI="mongodb://localhost:27017/test_student_db" SECRET_KEY=test \
                        pytest -v --junitxml=pytest-report.xml
                '''
            }
        }

        stage('Build') {
            steps {
                script { env.CURRENT_STAGE = 'build' }
                sh '''
                    docker build -t "$IMAGE" -t "$ECR_REGISTRY/$ECR_REPO:latest" .
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                script { env.CURRENT_STAGE = 'push' }
                // AWS auth comes from the Jenkins server's IAM instance role (no keys stored)
                sh '''
                    aws ecr get-login-password --region "$AWS_REGION" \
                        | docker login --username AWS --password-stdin "$ECR_REGISTRY"
                    docker push "$IMAGE"
                    docker push "$ECR_REGISTRY/$ECR_REPO:latest"
                '''
            }
        }

        stage('Deploy to EC2') {
            steps {
                script { env.CURRENT_STAGE = 'deploy' }
                withCredentials([
                    sshUserPrivateKey(credentialsId: 'ec2-ssh-key', keyFileVariable: 'SSH_KEY'),
                    string(credentialsId: 'mongo-uri',        variable: 'MONGO_URI'),
                    string(credentialsId: 'flask-secret-key', variable: 'FLASK_SECRET_KEY')
                ]) {
                    sh '''
                        SSH="ssh -i $SSH_KEY -o StrictHostKeyChecking=accept-new -o ConnectTimeout=15 $EC2_USER@$EC2_HOST"

                        # 1) ship runtime secrets to the instance (stdin, never on a command line / in git)
                        printf 'MONGO_URI=%s\\nSECRET_KEY=%s\\n' "$MONGO_URI" "$FLASK_SECRET_KEY" \
                            | $SSH 'umask 077; cat > "$HOME/flask-app.env"'

                        # 2) pull new image, replace the running container
                        $SSH "bash -s -- $IMAGE $ECR_REGISTRY $AWS_REGION $CONTAINER_NAME $APP_PORT" <<'REMOTE'
set -eu
IMAGE=$1; REGISTRY=$2; REGION=$3; NAME=$4; PORT=$5

aws ecr get-login-password --region "$REGION" | docker login --username AWS --password-stdin "$REGISTRY"
docker pull "$IMAGE"

echo "Currently running: $(docker ps --filter name=^/${NAME}$ --format '{{.Image}}' || true)"
docker stop "$NAME" >/dev/null 2>&1 || true
docker rm   "$NAME" >/dev/null 2>&1 || true

docker run -d --name "$NAME" --restart unless-stopped \
    -p "$PORT:5000" --env-file "$HOME/flask-app.env" "$IMAGE"

docker image prune -f >/dev/null
echo "Now running: $(docker ps --filter name=^/${NAME}$ --format '{{.Image}}')"
REMOTE
                    '''
                }
            }
        }

        stage('Verify') {
            steps {
                script { env.CURRENT_STAGE = 'verify' }
                // THE success gate: /health must return HTTP 200 (which also proves MongoDB connectivity)
                withCredentials([sshUserPrivateKey(credentialsId: 'ec2-ssh-key', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        ssh -i $SSH_KEY -o StrictHostKeyChecking=accept-new $EC2_USER@$EC2_HOST \
                            "bash -s -- $APP_PORT $CONTAINER_NAME" <<'REMOTE'
PORT=$1; NAME=$2
for i in $(seq 1 12); do
    code=$(curl -s -o /tmp/health.json -w '%{http_code}' --max-time 10 "http://localhost:$PORT/health" || true)
    echo "health attempt $i/12 -> HTTP $code"
    if [ "$code" = "200" ]; then cat /tmp/health.json; echo; exit 0; fi
    sleep 5
done
echo "HEALTH CHECK FAILED - last container logs:"
docker logs --tail 40 "$NAME" || true
exit 1
REMOTE
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker rm -f mongo-test-$BUILD_NUMBER >/dev/null 2>&1 || true'
            junit allowEmptyResults: true, testResults: 'pytest-report.xml'
        }

        success {
            script {
                def subject = "✅ SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER} deployed ${env.GIT_SHA}"
                echo """
=========== NOTIFICATION (success) ===========
${subject}
Branch        : ${env.BRANCH}
Commit SHA    : ${env.GIT_FULL}
Commit        : ${env.GIT_MSG} (by ${env.GIT_AUTHOR})
Image tag     : ${env.IMAGE_TAG}
Image in ECR  : ${env.IMAGE}
EC2 target    : ${env.EC2_USER}@${env.EC2_HOST}:${env.APP_PORT} (container: ${env.CONTAINER_NAME})
Pipeline run  : ${env.BUILD_URL}
==============================================
"""
                if (env.ENABLE_EMAIL == 'true') {
                    emailext(
                        to: env.NOTIFY_EMAIL,
                        mimeType: 'text/html',
                        subject: subject,
                        body: """
<h2 style="color:#1a7f37">✅ Deployment succeeded</h2>
<p>All stages passed and <b>/health returned HTTP 200</b> on the new container.</p>
<table cellpadding="6" border="1" style="border-collapse:collapse">
  <tr><td><b>Branch</b></td><td>${env.BRANCH}</td></tr>
  <tr><td><b>Commit SHA</b></td><td>${env.GIT_FULL}</td></tr>
  <tr><td><b>Commit</b></td><td>${env.GIT_MSG} (by ${env.GIT_AUTHOR})</td></tr>
  <tr><td><b>Docker image tag</b></td><td>${env.IMAGE_TAG}</td></tr>
  <tr><td><b>Image in ECR</b></td><td>${env.IMAGE}</td></tr>
  <tr><td><b>EC2 target updated</b></td><td>${env.EC2_USER}@${env.EC2_HOST}:${env.APP_PORT} (container: ${env.CONTAINER_NAME})</td></tr>
  <tr><td><b>Duration</b></td><td>${currentBuild.durationString}</td></tr>
  <tr><td><b>Pipeline run</b></td><td><a href="${env.BUILD_URL}">${env.BUILD_URL}</a></td></tr>
</table>
"""
                    )
                } else {
                    echo 'Email disabled (ENABLE_EMAIL=false): summary printed above instead.'
                }
            }
        }

        failure {
            script {
                def subject = "❌ FAILED at ${env.CURRENT_STAGE.toUpperCase()}: ${env.JOB_NAME} #${env.BUILD_NUMBER} (${env.GIT_SHA ?: 'unknown'})"
                echo """
=========== NOTIFICATION (failure) ===========
${subject}
Failed stage  : ${env.CURRENT_STAGE}
Branch        : ${env.BRANCH ?: env.GIT_BRANCH}
Commit SHA    : ${env.GIT_FULL ?: 'n/a'}
Commit        : ${env.GIT_MSG ?: ''}
Console logs  : ${env.BUILD_URL}console
==============================================
"""
                if (env.ENABLE_EMAIL == 'true') {
                    emailext(
                        to: env.NOTIFY_EMAIL,
                        mimeType: 'text/html',
                        attachLog: true,
                        subject: subject,
                        body: """
<h2 style="color:#cf222e">❌ Pipeline failed at stage: ${env.CURRENT_STAGE.toUpperCase()}</h2>
<p>Stages after <b>${env.CURRENT_STAGE}</b> were NOT run. Nothing new was promoted past this point.</p>
<table cellpadding="6" border="1" style="border-collapse:collapse">
  <tr><td><b>Failed stage</b></td><td>${env.CURRENT_STAGE} (test / build / push / deploy / verify)</td></tr>
  <tr><td><b>Branch</b></td><td>${env.BRANCH ?: env.GIT_BRANCH}</td></tr>
  <tr><td><b>Commit SHA</b></td><td>${env.GIT_FULL ?: 'n/a (failed before checkout finished)'}</td></tr>
  <tr><td><b>Commit</b></td><td>${env.GIT_MSG ?: ''} ${env.GIT_AUTHOR ? '(by ' + env.GIT_AUTHOR + ')' : ''}</td></tr>
  <tr><td><b>Console logs</b></td><td><a href="${env.BUILD_URL}console">${env.BUILD_URL}console</a></td></tr>
  <tr><td><b>Pipeline run</b></td><td><a href="${env.BUILD_URL}">${env.BUILD_URL}</a></td></tr>
</table>
<p>The full build log is attached.</p>
"""
                    )
                } else {
                    echo 'Email disabled (ENABLE_EMAIL=false): summary printed above instead.'
                }
            }
        }
    }
}