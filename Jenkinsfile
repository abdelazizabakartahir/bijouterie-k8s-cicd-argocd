pipeline {
    agent any

    environment {
        PATH = "C:\\Windows\\System32;C:\\Windows;C:\\Windows\\System32\\Wbem;C:\\Program Files\\Docker\\Docker\\resources\\bin;C:\\Program Files\\Git\\cmd;${PATH}"
        DOCKERHUB_USER = 'abdelaziz99142831'
        FRONTEND_IMAGE = "${DOCKERHUB_USER}/bijouterie-frontend"
        BACKEND_IMAGE  = "${DOCKERHUB_USER}/bijouterie-backend"
        DB_IMAGE       = "${DOCKERHUB_USER}/bijouterie-mysql"
        IMAGE_TAG      = "build-${BUILD_NUMBER}"
        GIT_REPO_URL   = 'https://github.com/abdelazizabakartahir/bijouterie-k8s-cicd-argocd.git'
        GIT_BRANCH     = 'main'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        // Stage 1 : Recuperation du code source depuis la branche main
        stage('Checkout') {
            steps {
                git branch: "${GIT_BRANCH}", url: "${GIT_REPO_URL}"
            }
        }

        // Stage 2 : Construction des images Docker sans toucher aux dossiers sources
        stage('Build') {
            steps {
                bat """
                    docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} ./frontend
                    docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} ./backend
                    docker build -t ${DB_IMAGE}:${IMAGE_TAG} ./database
                """
            }
        }

        // Stage 3 : Tag explicite (evite 'latest' comme tag cible dans les manifests)
        stage('Tag') {
            steps {
                bat """
                    docker tag ${FRONTEND_IMAGE}:${IMAGE_TAG} ${FRONTEND_IMAGE}:v${BUILD_NUMBER}
                    docker tag ${BACKEND_IMAGE}:${IMAGE_TAG} ${BACKEND_IMAGE}:v${BUILD_NUMBER}
                    docker tag ${DB_IMAGE}:${IMAGE_TAG} ${DB_IMAGE}:v${BUILD_NUMBER}
                """
            }
        }

        // Stage 4 : Connexion Docker Hub via 'dockerhub-credentials' et push des images
        stage('Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_TOKEN'
                )]) {
                    powershell """
                        \$env:DOCKER_CONFIG = Join-Path \$env:WORKSPACE '.docker'
                        New-Item -ItemType Directory -Force -Path \$env:DOCKER_CONFIG | Out-Null
                        \$token = \$env:DH_TOKEN.Trim()
                        \$token | docker login -u \$env:DH_USER --password-stdin
                        if (\$LASTEXITCODE -ne 0) { exit \$LASTEXITCODE }

                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                        if (\$LASTEXITCODE -ne 0) { exit \$LASTEXITCODE }

                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                        if (\$LASTEXITCODE -ne 0) { exit \$LASTEXITCODE }

                        docker push ${DB_IMAGE}:${IMAGE_TAG}
                        if (\$LASTEXITCODE -ne 0) { exit \$LASTEXITCODE }
                    """
                }
            }
        }

        // Stage 5 : Mise a jour des tags frontend/backend dans k8s/ + commit/push avec [skip ci]
        stage('Update Manifests') {
            steps {
                powershell """
                    \$lastMsg = git log -1 --pretty=%B
                    if (\$lastMsg -match '\\[skip ci\\]') {
                        Write-Output "Dernier commit contient [skip ci] : mise a jour k8s ignoree."
                        exit 0
                    }

                    (Get-Content 'k8s/09-frontend-deployment.yaml') -replace '${FRONTEND_IMAGE}:[^\\s"'']*', '${FRONTEND_IMAGE}:${IMAGE_TAG}' | Set-Content 'k8s/09-frontend-deployment.yaml'
                    (Get-Content 'k8s/06-backend-deployment.yaml')  -replace '${BACKEND_IMAGE}:[^\\s"'']*',  '${BACKEND_IMAGE}:${IMAGE_TAG}'  | Set-Content 'k8s/06-backend-deployment.yaml'

                    git config user.name "jenkins-ci"
                    git config user.email "jenkins-ci@local.invalid"
                    git add k8s/06-backend-deployment.yaml k8s/09-frontend-deployment.yaml

                    git diff --cached --quiet
                    if (\$LASTEXITCODE -ne 0) {
                        git commit -m "ci(k8s): set image tags to ${IMAGE_TAG} [skip ci]"
                        git push origin HEAD:${GIT_BRANCH}
                    } else {
                        Write-Output "Aucun changement dans k8s/."
                    }
                """
            }
        }
    }

    post {
        always {
            powershell """
                \$env:DOCKER_CONFIG = Join-Path \$env:WORKSPACE '.docker'
                docker logout 2>\$null
                if (Test-Path \$env:DOCKER_CONFIG) {
                    Remove-Item -Recurse -Force \$env:DOCKER_CONFIG
                }
            """
        }
    }
}