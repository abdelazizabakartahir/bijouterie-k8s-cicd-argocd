pipeline {
    agent any

    environment {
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
                sh """
                    docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} ./frontend
                    docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} ./backend
                    docker build -t ${DB_IMAGE}:${IMAGE_TAG} ./database
                """
            }
        }

        // Stage 3 : Tag explicite (evite 'latest' comme tag cible dans les manifests)
        stage('Tag') {
            steps {
                sh """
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
                    sh """
                        echo "\$DH_TOKEN" | docker login -u "\$DH_USER" --password-stdin
                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                        docker push ${DB_IMAGE}:${IMAGE_TAG}
                    """
                }
            }
        }

        // Stage 5 : Mise a jour des tags frontend/backend dans k8s/ + commit/push avec [skip ci]
        stage('Update Manifests') {
            steps {
                sh """
                    if git log -1 --pretty=%B | grep -q "\\[skip ci\\]"; then
                        echo "Dernier commit contient [skip ci] : mise a jour k8s ignoree."
                        exit 0
                    fi

                    sed -i "s|${FRONTEND_IMAGE}:[^[:space:]\\"']*|${FRONTEND_IMAGE}:${IMAGE_TAG}|g" k8s/09-frontend-deployment.yaml
                    sed -i "s|${BACKEND_IMAGE}:[^[:space:]\\"']*|${BACKEND_IMAGE}:${IMAGE_TAG}|g" k8s/06-backend-deployment.yaml

                    git config user.name "jenkins-ci"
                    git config user.email "jenkins-ci@local.invalid"
                    git add k8s/06-backend-deployment.yaml k8s/09-frontend-deployment.yaml
                    if ! git diff --cached --quiet; then
                        git commit -m "ci(k8s): set image tags to ${IMAGE_TAG} [skip ci]"
                        git push origin HEAD:${GIT_BRANCH}
                    else
                        echo "Aucun changement dans k8s/."
                    fi
                """
            }
        }
    }

    post {
        always {
            sh "docker logout || true"
        }
    }
}