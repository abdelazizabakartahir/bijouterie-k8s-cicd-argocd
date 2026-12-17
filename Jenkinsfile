pipeline {
    agent any

    environment {
        PATH = "C:\\Windows\\System32;C:\\Windows\\System32\\WindowsPowerShell\\v1.0;C:\\Windows;C:\\Windows\\System32\\Wbem;C:\\Program Files\\Docker\\Docker\\resources\\bin;C:\\Program Files\\Git\\cmd;${PATH}"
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
                    bat """
                        set "DOCKER_CONFIG=%WORKSPACE%\\.docker"
                        if not exist "%DOCKER_CONFIG%" mkdir "%DOCKER_CONFIG%"
                        set "PS=%SystemRoot%\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"
                        "%PS%" -NoProfile -ExecutionPolicy Bypass -Command "\$u = [Environment]::GetEnvironmentVariable('DH_USER').Trim(); \$t = [Environment]::GetEnvironmentVariable('DH_TOKEN').Trim(); \$t | docker login -u \$u --password-stdin; if (\$LASTEXITCODE -ne 0) { exit \$LASTEXITCODE }"
                        if errorlevel 1 exit /b %errorlevel%

                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                        if errorlevel 1 exit /b %errorlevel%

                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                        if errorlevel 1 exit /b %errorlevel%

                        docker push ${DB_IMAGE}:${IMAGE_TAG}
                        if errorlevel 1 exit /b %errorlevel%
                    """
                }
            }
        }

        // Stage 5 : Mise a jour des tags frontend/backend dans k8s/ + commit/push avec [skip ci]
        stage('Update Manifests') {
            steps {
                bat """
                    > update_manifests.ps1 echo \$msg = git log -1 --pretty=%%B
                    >> update_manifests.ps1 echo if (\$msg -match '\\[skip ci\\]') { exit 0 }
                    >> update_manifests.ps1 echo (Get-Content -Raw 'k8s/09-frontend-deployment.yaml') -replace '${FRONTEND_IMAGE}:[^\\s"''\\r\\n]+', '${FRONTEND_IMAGE}:${IMAGE_TAG}' ^| Set-Content -NoNewline 'k8s/09-frontend-deployment.yaml'
                    >> update_manifests.ps1 echo (Get-Content -Raw 'k8s/06-backend-deployment.yaml') -replace '${BACKEND_IMAGE}:[^\\s"''\\r\\n]+', '${BACKEND_IMAGE}:${IMAGE_TAG}' ^| Set-Content -NoNewline 'k8s/06-backend-deployment.yaml'

                    set "PS=%SystemRoot%\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"
                    "%PS%" -NoProfile -ExecutionPolicy Bypass -File "update_manifests.ps1"
                    set "RC=%errorlevel%"
                    if exist "update_manifests.ps1" del /f /q "update_manifests.ps1"
                    if not "%RC%"=="0" exit /b %RC%

                    git config user.name "jenkins-ci"
                    git config user.email "jenkins-ci@local.invalid"
                    git add k8s/06-backend-deployment.yaml k8s/09-frontend-deployment.yaml

                    git diff --cached --quiet
                    if errorlevel 1 (
                        git commit -m "ci(k8s): set image tags to ${IMAGE_TAG} [skip ci]"
                        git push origin HEAD:${GIT_BRANCH}
                        if errorlevel 1 exit /b %errorlevel%
                    ) else (
                        echo Aucun changement dans k8s/.
                    )
                """
            }
        }
    }

    post {
        always {
            bat """
                set "DOCKER_CONFIG=%WORKSPACE%\\.docker"
                docker logout >nul 2>&1
                if exist "%DOCKER_CONFIG%" rmdir /s /q "%DOCKER_CONFIG%"
            """
        }
    }
}