pipeline {
    agent any

    environment {
        IMAGE = "ghcr.io/${GITHUB_OWNER}/anil-devops-cicd:${BUILD_NUMBER}"
        pipeline {
    agent any

    environment {
        IMAGE = "ghcr.io/${GITHUB_OWNER}/anil-devops-cicd:${BUILD_NUMBER}"
        pipeline {
    agent any

    environment {
        IMAGE = "ghcr.io/${GITHUB_OWNER}/anil-devops-cicd:${BUILD_NUMBER}"
        GITHUB_OWNER = 'chopparaanil'
        K8S_SERVER = "https://172.31.25.197:6443"
        K8S_NAMESPACE = "devops-demo"
    }

    stages {
        stage('Validate') {
            steps {
                sh '''
                    test -f index.html
                    test -f Dockerfile
                    test -f k8s/deployment.yaml
                    test -f k8s/service.yaml
                    echo "Project validation successful"
                '''
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'ghcr-credentials',
                    usernameVariable: 'GHCR_USER',
                    passwordVariable: 'GHCR_TOKEN'
                )]) {
                    sh '''
                        echo "$GHCR_TOKEN" | docker login ghcr.io \
                            -u "$GHCR_USER" --password-stdin
                        docker build -t "$IMAGE" .
                        docker push "$IMAGE"
                        docker logout ghcr.io
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    string(credentialsId: 'k8s-token', variable: 'K8S_TOKEN'),
                    file(credentialsId: 'k8s-ca', variable: 'K8S_CA')
                ]) {
                    sh '''
                        set +x
                        KCFG=$(mktemp)
                        trap 'rm -f "$KCFG"' EXIT

                        kubectl config --kubeconfig="$KCFG" set-cluster demo \
                            --server="$K8S_SERVER" \
                            --certificate-authority="$K8S_CA" \
                            --embed-certs=true

                        kubectl config --kubeconfig="$KCFG" set-credentials jenkins-deployer \
                            --token="$K8S_TOKEN"

                        kubectl config --kubeconfig="$KCFG" set-context demo \
                            --cluster=demo \
                            --user=jenkins-deployer \
                            --namespace="$K8S_NAMESPACE"

                        kubectl config --kubeconfig="$KCFG" use-context demo

                        sed "s|IMAGE_PLACEHOLDER|$IMAGE|g" k8s/deployment.yaml \
                            | kubectl --kubeconfig="$KCFG" apply -f -

                        kubectl --kubeconfig="$KCFG" apply -f k8s/service.yaml

                        kubectl --kubeconfig="$KCFG" rollout status \
                            deployment/anil-web -n "$K8S_NAMESPACE" --timeout=180s
                    '''
                }
            }
        }
    }
}
        K8S_SERVER = "https://172.31.25.197:6443"
        K8S_NAMESPACE = "devops-demo"
    }

    stages {
        stage('Validate') {
            steps {
                sh '''
                    test -f index.html
                    test -f Dockerfile
                    test -f k8s/deployment.yaml
                    test -f k8s/service.yaml
                    echo "Project validation successful"
                '''
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'ghcr-credentials',
                    usernameVariable: 'GHCR_USER',
                    passwordVariable: 'GHCR_TOKEN'
                )]) {
                    sh '''
                        echo "$GHCR_TOKEN" | docker login ghcr.io \
                            -u "$GHCR_USER" --password-stdin
                        docker build -t "$IMAGE" .
                        docker push "$IMAGE"
                        docker logout ghcr.io
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    string(credentialsId: 'k8s-token', variable: 'K8S_TOKEN'),
                    file(credentialsId: 'k8s-ca', variable: 'K8S_CA')
                ]) {
                    sh '''
                        set +x
                        KCFG=$(mktemp)
                        trap 'rm -f "$KCFG"' EXIT

                        kubectl config --kubeconfig="$KCFG" set-cluster demo \
                            --server="$K8S_SERVER" \
                            --certificate-authority="$K8S_CA" \
                            --embed-certs=true

                        kubectl config --kubeconfig="$KCFG" set-credentials jenkins-deployer \
                            --token="$K8S_TOKEN"

                        kubectl config --kubeconfig="$KCFG" set-context demo \
                            --cluster=demo \
                            --user=jenkins-deployer \
                            --namespace="$K8S_NAMESPACE"

                        kubectl config --kubeconfig="$KCFG" use-context demo

                        sed "s|IMAGE_PLACEHOLDER|$IMAGE|g" k8s/deployment.yaml \
                            | kubectl --kubeconfig="$KCFG" apply -f -

                        kubectl --kubeconfig="$KCFG" apply -f k8s/service.yaml

                        kubectl --kubeconfig="$KCFG" rollout status \
                            deployment/anil-web -n "$K8S_NAMESPACE" --timeout=180s
                    '''
                }
            }
        }
    }
}
        K8S_SERVER = "https://172.31.25.197:6443"
        K8S_NAMESPACE = "devops-demo"
    }

    stages {
        stage('Validate') {
            steps {
                sh '''
                    test -f index.html
                    test -f Dockerfile
                    test -f k8s/deployment.yaml
                    test -f k8s/service.yaml
                    echo "Project validation successful"
                '''
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'ghcr-credentials',
                    usernameVariable: 'GHCR_USER',
                    passwordVariable: 'GHCR_TOKEN'
                )]) {
                    sh '''
                        echo "$GHCR_TOKEN" | docker login ghcr.io \
                            -u "$GHCR_USER" --password-stdin
                        docker build -t "$IMAGE" .
                        docker push "$IMAGE"
                        docker logout ghcr.io
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    string(credentialsId: 'k8s-token', variable: 'K8S_TOKEN'),
                    file(credentialsId: 'k8s-ca', variable: 'K8S_CA')
                ]) {
                    sh '''
                        set +x
                        KCFG=$(mktemp)
                        trap 'rm -f "$KCFG"' EXIT

                        kubectl config --kubeconfig="$KCFG" set-cluster demo \
                            --server="$K8S_SERVER" \
                            --certificate-authority="$K8S_CA" \
                            --embed-certs=true

                        kubectl config --kubeconfig="$KCFG" set-credentials jenkins-deployer \
                            --token="$K8S_TOKEN"

                        kubectl config --kubeconfig="$KCFG" set-context demo \
                            --cluster=demo \
                            --user=jenkins-deployer \
                            --namespace="$K8S_NAMESPACE"

                        kubectl config --kubeconfig="$KCFG" use-context demo

                        sed "s|IMAGE_PLACEHOLDER|$IMAGE|g" k8s/deployment.yaml \
                            | kubectl --kubeconfig="$KCFG" apply -f -

                        kubectl --kubeconfig="$KCFG" apply -f k8s/service.yaml

                        kubectl --kubeconfig="$KCFG" rollout status \
                            deployment/anil-web -n "$K8S_NAMESPACE" --timeout=180s
                    '''
                }
            }
        }
    }
}
