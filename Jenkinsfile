pipeline {
    agent {
        label 'sp23-bcs-023-linux'
    }

    environment {
        RECEIVER_URL       = 'http://host.docker.internal:5001/report'
        RECEIVER_TOKEN     = 'my-secret-token-123'
        GITHUB_REPOSITORY  = 'ztalha-dev/assignment-portal-jenkins'
        GITHUB_REF_NAME    = "${env.GIT_BRANCH ?: 'main'}"
        GITHUB_SHA         = "${env.GIT_COMMIT ?: 'unknown'}"
        GITHUB_RUN_ID      = "${env.BUILD_ID}"
        GITHUB_RUN_NUMBER  = "${env.BUILD_NUMBER}"
        GITHUB_RUN_ATTEMPT = '1'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    echo "Job Name: ${JOB_NAME}"
                    echo "Build Number: ${BUILD_NUMBER}"
                    echo "Agent Name: ${NODE_NAME}"
                    python3 --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh '''
                        mkdir -p reports
                        . .venv/bin/activate
                        pytest -v --junitxml=reports/junit.xml
                    '''
                }
            }
        }

        stage('Generate Report') {
            steps {
                sh '''
                    . .venv/bin/activate
                    python3 scripts/build_report.py reports/junit.xml test-report.json
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'test-report.json, reports/junit.xml', allowEmptyArchive: true
            }
        }

        stage('Send Report') {
            steps {
                sh '''
                    curl --fail-with-body --silent --show-error --max-time 15 \
                         -X POST "${RECEIVER_URL}" \
                         -H "Content-Type: application/json" \
                         -H "X-Report-Token: ${RECEIVER_TOKEN}" \
                         --data-binary @test-report.json
                '''
            }
        }
    }
}
