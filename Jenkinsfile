currentBuild.displayName = "MicroService-distribution-service-#${currentBuild.number}"

pipeline {
    agent any
    tools {
        maven "Maven"
    }

    environment {
        SONAR_LOGIN             = credentials('Sonarqube_token_latest')
        SONAR_HOST_URL          = "${env.SonarQubeServer}"
        SCANNER_HOME            = tool 'SonarQubeScanner'
        ECR_IMAGE_TAG_DEV       = "${DEV_ECR_IMAGE_TAG}"
        ECR_IMAGE_TAG_STAGE     = "${STAGE_ECR_IMAGE_TAG}"
        ECR_IMAGE_TAG_PROD      = "${PROD_ECR_IMAGE_TAG}"                                                 
        ECR_REPO_URL            = "${ECR_REPO}"
        TF_REPO_URL_DEV         = "${TF_REPO_URL}"
        BRANCH_NAMES            = "${env.GIT_BRANCH.substring(env.GIT_BRANCH.lastIndexOf('/') + 1).toLowerCase()}"
        PROFILE                 = BRANCH_NAMES.replace("development", "dev").replace("staging", "stage").replace("production", "prod")
        BRANCH_NAME             = BRANCH_NAMES.replace("development", "dev").replace("staging", "stage").replace("production", "prod")
        IMAGE_TAG               = BRANCH_NAME.replace("dev", "${ECR_IMAGE_TAG_DEV}").replace("stage", "${ECR_IMAGE_TAG_STAGE}").replace("prod", "${ECR_IMAGE_TAG_PROD}")
        PROPERTIES_FILE         = "src/main/resources/application-${PROFILE}.properties"
        microservice            = "distribution-service"
        ALLOWED_USERS           = credentials('allowed_users')
    }

    stages {
        stage('Validation') {
            steps {
                script {
                    // Get the branch name
                    def branchName = env.BRANCH_NAME ?: env.GIT_BRANCH
                    echo "Branch Name: ${branchName}"

                    // Split the allowed users string into a list
                    def allowedUsers = ALLOWED_USERS.split(',')

                    // Check if the branch is production
                    if (branchName.contains('prod')) {
                        // Get the user who triggered the job
                        def currentUser = env.BUILD_USER ?: 'unknown'
                        echo "Triggered by User: ${currentUser}"

                        // Check if the user is in the allowed users list
                        if (allowedUsers.contains(currentUser)) {
                            echo "User ${currentUser} is authorized to run this job."
                            // Continue with the pipeline
                        } else {
                            error "You are not authorized to run this job."
                        }
                    } else {
                        echo "Non-prod branch detected. Skipping validation check."
                    }
                }
            }
        }

        stage('Building ${microservice}') {
            steps {
                // Execute Maven build
                sh '''
                pwd
                echo "${IMAGE_TAG}"
                ls -la
                mvn clean install
                '''
            }
        }
        stage ('CODE ANALYSIS WITH CHECKSTYLE') {
            steps {
                sh '''
                mvn checkstyle:checkstyle
                '''
            }
            post {
                success {
                    echo 'Generated Analysis Result'
                }
            }
        }
        stage('CODE ANALYSIS with SONARQUBE') {
            when {
                expression { BRANCH_NAME != 'stage' && BRANCH_NAME != 'prod' }
            }
            steps {
                script {
                    withSonarQubeEnv('SonarQubeServer') {
                        sh """
                            \${SCANNER_HOME}/bin/sonar-scanner \
                            -Dsonar.projectKey=driftin2-${microservice} \
                            -Dsonar.projectName=driftin2-${microservice} \
                            -Dsonar.projectVersion=1.0 \
                            -Dsonar.sources=src \
                            -Dsonar.java.binaries=target/classes \
                            -Dsonar.java.libraries=target/*.jar \
                            -Dsonar.junit.reportPaths=target/surefire-reports \
                            -Dsonar.exclusions="src/test/java/**,src/**/*.xml,src/**/*.yaml,src/**/*.properties,**/distributionServiceApplication.java,src/**/aspect/**,src/**/repository/**,src/**/**/*.html" \
                            -Dsonar.coverage.exclusions="src/**/dto/**/*.java,src/**/enums/**/*.java,src/**/dto/*.java,src/**/repository/**,src/**/*.xml,src/**/*.yaml,src/**/*.properties,src/**/config/*.java,src/**/constants/*.java,**/distributionServiceApplication.java,src/**/**/*.html" \
                            -Dsonar.token=\"${env.SONAR_LOGIN}\" \
                            -Dsonar.host.url=\"${env.SONAR_HOST_URL}\"
                        """
                    }
                }
            }
        }

        stage("Quality Gate") {
            when {
                expression { BRANCH_NAME != 'stage' && BRANCH_NAME != 'prod' }
            }
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    script {
                        def qg = waitForQualityGate() 
                        if (qg.status != 'OK') {
                            error "Pipeline aborted due to quality gate failure: ${qg.status}"
                        }
                    }
                }
            }
        }

        stage('Building Image') {
            when {
                expression { env.CHANGE_ID == null }
            }          
            steps {
                script {
                    // Build Docker image with build arguments
                    sh '''
                        aws secretsmanager get-secret-value --secret-id driftinv2appaccess --query SecretString --output text > secret_file.json
                        set +x
                        docker build -t ${BRANCH_NAME}-${microservice}-${BUILD_NUMBER} \
                                     --build-arg PROFILE=${PROFILE} \
                                     --build-arg PROPERTIES_FILE=${PROPERTIES_FILE} \
                                     --build-arg AWS_ACCESS_KEY_ID=$(jq -r '.accessKeyId' secret_file.json) \
                                     --build-arg AWS_SECRET_ACCESS_KEY=$(jq -r '.secretaccesskey' secret_file.json) \
                                     .
                        set -x 
                        docker tag ${BRANCH_NAME}-${microservice}-${BUILD_NUMBER} ${IMAGE_TAG}:${BRANCH_NAME}-${microservice}-${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Push Image to ECR Repo') {
            when {
                expression { env.CHANGE_ID == null }
            }          
            steps {
                sh '''
                    aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin ${ECR_REPO_URL}
                    docker push ${IMAGE_TAG}:${BRANCH_NAME}-${microservice}-${BUILD_NUMBER}
                    sudo docker rmi -f ${IMAGE_TAG}:${BRANCH_NAME}-${microservice}-${BUILD_NUMBER}
                '''
            }
        }

        stage('TF code Checkin') {
            when {
                expression { env.CHANGE_ID == null }
            }          
            steps {
                script {
                    checkout scmGit(
                        branches: [[name: '*/development']],
                        extensions: [],
                        userRemoteConfigs: [[credentialsId: 'Jenkins-functional-account', url: TF_REPO_URL_DEV]]
                    )
                }
            }
        }

        stage('Deployment Stage') {
            when {
                expression { env.CHANGE_ID == null }
            }          
            steps {
                sh '''
                    cd Application/${PROFILE}/ecs_services/${microservice}/
                    pwd
                    rm -rf .terraform
                    rm -rf .terraform.lock.hcl
                    terraform init -backend-config=${microservice}.config
                    pwd
                    ls -la
                    terraform plan -var-file="${microservice}.tfvars" -var="docker_image_url=${IMAGE_TAG}:${BRANCH_NAME}-${microservice}-${BUILD_NUMBER}"
                    terraform apply -var-file="${microservice}.tfvars" -var="docker_image_url=${IMAGE_TAG}:${BRANCH_NAME}-${microservice}-${BUILD_NUMBER}" -auto-approve              
                '''
            }
        }

        stage('Clean Workspace') {          
            steps {
                deleteDir()
            }
        } 
    }
}
