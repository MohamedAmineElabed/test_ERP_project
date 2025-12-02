pipeline {
    agent any

    environment {
        image_name     = 'azerfarhat/erp-devops'
        container_name = 'erp-DevOps-test'
        test_port      = 8088 
        deploy_port    = 8087 
    }

    stages {
        stage('Checkout') {
            steps {
                echo "récupération du code..."
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                script {
                    if (env.CHANGE_ID) {
                        env.BUILD_TAG = "pr-${env.CHANGE_ID}-build-${env.BUILD_NUMBER}"
                    } else if (env.BRANCH_NAME == 'dev') {
                        env.BUILD_TAG = "dev-build-${env.BUILD_NUMBER}"
                    } else if (env.TAG_NAME) {
                        env.BUILD_TAG = env.TAG_NAME
                    } else {
                        env.BUILD_TAG = "local-build-${env.BUILD_NUMBER}"
                    }
                    echo "le tag pour cette exécution sera : ${env.BUILD_TAG}"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "construction de l'image docker react..."
                bat "docker build -t ${IMAGE_NAME}:${BUILD_TAG} ."
            }
        }

        // DÉBUT DE LA PARALLÉLISATION
        stage('Verification and Archiving') {
            parallel {
                // BRANCHE 1 : Lancement du conteneur et Tests
                stage('Integration Tests') {
                    steps {
                        echo "--- Phase de Test ---"
                        echo "démarrage du conteneur ${CONTAINER_NAME} pour le test sur le port ${TEST_PORT}..."
                        // Démarrage
                        bat "docker run -d --name ${CONTAINER_NAME} -p ${TEST_PORT}:80 ${IMAGE_NAME}:${BUILD_TAG}"
                        
                        // Smoke Test
                        script {
                            echo "attente que le serveur nginx démarre..."
                            bat "ping -n 6 127.0.0.1 > NUL" // Petite pause (sleep windows)

                            echo "vérification que le titre de la page sur http://localhost:${TEST_PORT} contient 'mini erp'..."
                            bat "curl --silent --fail http://localhost:${TEST_PORT} | findstr \"Mini ERP\""

                            echo "smoke test pass: le serveur web répond et le contenu attendu est présent."
                        }
                    }
                }

                // BRANCHE 2 : Extraction et Archivage des fichiers
                stage('Archive Artifacts') {
                    steps {
                        script {
                            try {
                                echo "--- Phase d'Archivage ---"
                                echo "extraction des artefacts depuis l'image docker..."
                                // On utilise un nom de conteneur temporaire unique pour éviter les conflits
                                bat "docker create --name temp-extractor-${BUILD_NUMBER} ${IMAGE_NAME}:${BUILD_TAG}"
                                bat "docker cp temp-extractor-${BUILD_NUMBER}:/usr/share/nginx/html ./dist"
                                echo "archivage du build..."
                                archiveArtifacts artifacts: 'dist/**/*', allowEmptyArchive: true
                            } finally {
                                echo "nettoyage du conteneur d'extraction..."
                                bat "docker rm -f temp-extractor-${BUILD_NUMBER} || exit 0"
                            }
                        }
                    }
                }
            }
        }
        // FIN DE LA PARALLÉLISATION

        stage('Deploy Container') {
            when {
                branch 'dev'
            }
            steps {
                script {
                    echo "déploiement automatique du conteneur final sur le port ${DEPLOY_PORT}..."
                    bat "docker rm -f erp-app || exit 0"
                    bat "docker run -d -p ${DEPLOY_PORT}:80 --name erp-app --restart always ${IMAGE_NAME}:${BUILD_TAG}"
                    echo "conteneur déployé sur : http://localhost:${DEPLOY_PORT}"
                }
            }
        }

        stage('Publish Versioned Build') {
            when {
                tag pattern: "v*.*.*", comparator: 'REGEXP'
            }
            steps {
                echo "ceci est un build de release..."
            }
        }
    }

    post {
        always {
            // Nettoyage du conteneur de test s'il existe encore
            echo "nettoyage final..."
            bat "docker stop ${CONTAINER_NAME} || exit 0"
            bat "docker rm -f ${CONTAINER_NAME} || exit 0"
        }
    }
}