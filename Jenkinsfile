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
        stage('Checkout') {
            steps {
                git branch: "${GIT_BRANCH}", url: "${GIT_REPO_URL}"
            }
        }

        stage('Build') {
            steps {
                bat """
                    docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} ./frontend
                    docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} ./backend
                    docker build -t ${DB_IMAGE}:${IMAGE_TAG} ./database
                """
            }
        }

        stage('Tag') {
            steps {
                bat """
                    docker tag ${FRONTEND_IMAGE}:${IMAGE_TAG} ${FRONTEND_IMAGE}:v${BUILD_NUMBER}
                    docker tag ${BACKEND_IMAGE}:${IMAGE_TAG} ${BACKEND_IMAGE}:v${BUILD_NUMBER}
                    docker tag ${DB_IMAGE}:${IMAGE_TAG} ${DB_IMAGE}:v${BUILD_NUMBER}
                """
            }
        }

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

        stage('Update Manifests') {
            steps {
                script {
                    def psScript = """
\$ErrorActionPreference = 'Stop'
\$msg = git log -1 --pretty=%B
if (\$msg -match '\\[skip ci\\]') {
    Write-Output 'Commit [skip ci] detecte, mise a jour ignoree.'
    exit 0
}

\$fe = 'k8s/09-frontend-deployment.yaml'
\$be = 'k8s/06-backend-deployment.yaml'

(Get-Content -Raw \$fe) -replace '${FRONTEND_IMAGE}:[^\\s"'']+', '${FRONTEND_IMAGE}:${IMAGE_TAG}' | Set-Content -NoNewline \$fe
(Get-Content -Raw \$be) -replace '${BACKEND_IMAGE}:[^\\s"'']+', '${BACKEND_IMAGE}:${IMAGE_TAG}' | Set-Content -NoNewline \$be
"""
                    writeFile file: 'update_manifests.ps1', text: psScript
                }
                bat """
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
                        if errorlevel 1 exit /b %errorlevel%
                    ) else (
                        echo Aucun changement dans k8s/.
                    )
                """
                withCredentials([usernamePassword(
                    credentialsId: 'github-credentials',
                    usernameVariable: 'GH_USER',
                    passwordVariable: 'GH_TOKEN'
                )]) {
                    bat """
                        set "GIT_TERMINAL_PROMPT=0"
                        git log -1 --pretty=%%B | findstr /C:"[skip ci]" >nul
                        if not errorlevel 1 (
                            git push "https://%GH_USER%:%GH_TOKEN%@github.com/abdelazizabakartahir/bijouterie-k8s-cicd-argocd.git" HEAD:${GIT_BRANCH}
                            if errorlevel 1 exit /b %errorlevel%
                        )
                    """
                }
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