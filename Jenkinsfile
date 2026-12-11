// Pipeline CI/CD: pruebas, imagen en ACR y despliegue en AKS para dev, qa y prd.

// Renderiza k8s.yml para un ambiente, lo aplica en el AKS y espera a que el despliegue quede listo.
def desplegar(String ambiente, String apiUrl) {
    withEnv(["ENV=${ambiente}", "API_PROVIDER_URL=${apiUrl}"]) {
        sh '''
          echo ">>> Renderizando k8s.yml para $ENV..."
          envsubst < k8s.yml > "k8s-$ENV.yml"
          cat "k8s-$ENV.yml"

          echo ">>> Aplicando en AKS..."
          kubectl apply -f "k8s-$ENV.yml"
          kubectl rollout status "deployment/my-nodejs-app-$APELLIDO-$ENV" --timeout=180s
        '''
    }
}

// Espera a que Azure asigne la IP pública del Service y la imprime.
def imprimirIp(String ambiente) {
    withEnv(["ENV=${ambiente}"]) {
        sh '''
          SERVICE_NAME="my-nodejs-service-$APELLIDO-$ENV"
          echo ">>> Esperando la IP pública de $SERVICE_NAME..."
          for i in $(seq 1 36); do
            LB_IP=$(kubectl get svc "$SERVICE_NAME" -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
            if [ -n "$LB_IP" ]; then
              echo ">>> [$ENV] Servicio disponible en: http://$LB_IP/api-docs/"
              exit 0
            fi
            sleep 5
          done
          echo ">>> No se asignó IP al LoadBalancer en 3 minutos."
          exit 1
        '''
    }
}

pipeline {
    agent {
        docker { image 'devops-agent:latest' }
    }

    environment {
        APELLIDO         = "huaman"
        ACR_NAME         = "acrhuaman"
        ACR_LOGIN_SERVER = "${ACR_NAME}.azurecr.io"
        IMAGE_NAME       = "my-nodejs-app-${APELLIDO}"
        RESOURCE_GROUP   = "rg-cicd-terraform-app-${APELLIDO}"
        AKS_NAME         = "aks-cicd-${APELLIDO}"
    }

    stages {
        stage('[CI] Instalar dependencias') {
            steps {
                sh 'npm install'
            }
        }

        stage('[CI] Pruebas unitarias') {
            steps {
                sh 'npm run test:unit'
            }
        }

        stage('[CI] Pruebas de integración') {
            steps {
                sh 'npm run test:integration'
            }
        }

        stage('[CI] Azure Login') {
            steps {
                withCredentials([
                    string(credentialsId: 'azure-clientId',       variable: 'AZ_CLIENT_ID'),
                    string(credentialsId: 'azure-clientSecret',   variable: 'AZ_CLIENT_SECRET'),
                    string(credentialsId: 'azure-tenantId',       variable: 'AZ_TENANT_ID'),
                    string(credentialsId: 'azure-subscriptionId', variable: 'AZ_SUBSCRIPTION_ID')
                ]) {
                    sh '''
                      echo ">>> Azure login..."
                      az login --service-principal \
                        --username="$AZ_CLIENT_ID" \
                        --password="$AZ_CLIENT_SECRET" \
                        --tenant="$AZ_TENANT_ID" --output none

                      az account set --subscription "$AZ_SUBSCRIPTION_ID"
                    '''
                }
            }
        }

        stage('[CI] AKS Credentials') {
            steps {
                sh '''
                  echo ">>> Obteniendo credenciales de AKS..."
                  az aks get-credentials \
                    --resource-group "$RESOURCE_GROUP" \
                    --name "$AKS_NAME" \
                    --overwrite-existing
                '''
            }
        }

        stage('[CI] Generar ID corto del commit') {
            steps {
                script {
                    env.IMAGE_TAG = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    echo "IMAGE_TAG generado: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('[CI] Build and Push Docker Image') {
            steps {
                sh '''
                  echo ">>> Login al ACR..."
                  az acr login --name "$ACR_NAME"

                  echo ">>> Build de imagen..."
                  docker build -t "$ACR_LOGIN_SERVER/$IMAGE_NAME:$IMAGE_TAG" .

                  echo ">>> Push al ACR..."
                  docker push "$ACR_LOGIN_SERVER/$IMAGE_NAME:$IMAGE_TAG"
                '''
            }
        }

        stage('[CD-DEV] Deploy a AKS') {
            steps {
                script { desplegar('dev', 'https://dev.api.com') }
            }
        }

        stage('[CD-DEV] Imprimir IP del servicio') {
            steps {
                script { imprimirIp('dev') }
            }
        }

        stage('Aprobación QA') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input message: '¿Aprobar despliegue a QA?', ok: 'Sí, desplegar en QA'
                }
            }
        }

        stage('[CD-QA] Deploy a AKS') {
            steps {
                script { desplegar('qa', 'https://qa.api.com') }
            }
        }

        stage('[CD-QA] Imprimir IP del servicio') {
            steps {
                script { imprimirIp('qa') }
            }
        }

        stage('Aprobación PRD') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input message: '¿Aprobar despliegue a Producción?', ok: 'Sí, desplegar en PRD'
                }
            }
        }

        stage('[CD-PRD] Deploy a AKS') {
            steps {
                script { desplegar('prd', 'https://api.com') }
            }
        }

        stage('[CD-PRD] Imprimir IP del servicio') {
            steps {
                script { imprimirIp('prd') }
            }
        }
    }

    post {
        success {
            echo "Pipeline CI/CD completado: dev, qa y prd desplegados"
        }
        failure {
            echo "Pipeline falló en algún stage"
        }
        aborted {
            echo "Pipeline abortado o despliegue no aprobado"
        }
    }
}
