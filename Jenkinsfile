currentBuild.displayName = "MicroService-distribution-service-#${currentBuild.number}"

def allowed_users = "admin,rsable"

pipeline {
    agent any
    tools {
        maven "Maven"
    }

    environment {
        BRANCH_NAME             = "main"
        IMAGE_TAG               = BRANCH_NAME.replace("dev", "${ECR_IMAGE_TAG_DEV}").replace("stage", "${ECR_IMAGE_TAG_STAGE}").replace("prod", "${ECR_IMAGE_TAG_PROD}")
        PROPERTIES_FILE         = "src/main/resources/application-${PROFILE}.properties"
        microservice            = "demo-service"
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
    }
}
