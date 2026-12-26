pipeline {
    agent any

    environment {
        PATH = "/var/jenkins_home/bin:${env.PATH}"
        KUBECONFIG = "/var/jenkins_home/.kube/config"
    }

    stages {
        stage('1. Preparar herramientas (kubectl)') {
            steps {
                sh '''
                    mkdir -p /var/jenkins_home/bin
                    if [ ! -f /var/jenkins_home/bin/kubectl ]; then
                        docker rm -f temp-kubectl || true
                        docker create --name temp-kubectl registry.k8s.io/kubectl:v1.36.1
                        docker cp temp-kubectl:/bin/kubectl /var/jenkins_home/bin/kubectl
                        docker rm -f temp-kubectl
                        chmod +x /var/jenkins_home/bin/kubectl
                    fi
                '''
            }
        }

        stage('2. Construir imagen Docker') {
            steps {
                sh 'docker build -t virtualtabletop:local .'
            }
        }

        stage('3. Desplegar en Kubernetes (3 réplicas)') {
            steps {
                sh '''
                    cat <<EOF > k8s-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: virtualtabletop-deployment
  labels:
    app: virtualtabletop
spec:
  replicas: 3
  selector:
    matchLabels:
      app: virtualtabletop
  template:
    metadata:
      labels:
        app: virtualtabletop
    spec:
      containers:
      - name: virtualtabletop
        image: virtualtabletop:local
        imagePullPolicy: Never
        ports:
        - containerPort: 8272
        livenessProbe:
          httpGet:
            path: /
            port: 8272
          initialDelaySeconds: 15
          periodSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /
            port: 8272
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: virtualtabletop-service
spec:
  type: LoadBalancer
  selector:
    app: virtualtabletop
  ports:
    - protocol: TCP
      port: 8272
      targetPort: 8272
EOF
                    kubectl --insecure-skip-tls-verify apply -f k8s-deployment.yaml
                    kubectl --insecure-skip-tls-verify rollout restart deployment/virtualtabletop-deployment
                    kubectl --insecure-skip-tls-verify rollout status deployment/virtualtabletop-deployment --timeout=120s
                '''
            }
        }

        stage('4. Verificar escalado y autorrecuperación') {
            steps {
                sh '''
                    kubectl --insecure-skip-tls-verify get pods -l app=virtualtabletop -o wide
                    kubectl --insecure-skip-tls-verify get svc virtualtabletop-service
                    POD_A_ELIMINAR=$(kubectl --insecure-skip-tls-verify get pods -l app=virtualtabletop -o jsonpath='{.items[0].metadata.name}')
                    kubectl --insecure-skip-tls-verify delete pod "$POD_A_ELIMINAR"
                    kubectl --insecure-skip-tls-verify rollout status deployment/virtualtabletop-deployment --timeout=90s
                    kubectl --insecure-skip-tls-verify get pods -l app=virtualtabletop -o wide
                '''
            }
        }
    }
}
