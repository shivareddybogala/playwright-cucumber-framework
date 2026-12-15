pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    parameters {
        choice(name: 'TEST_ENV', choices: ['LOCAL', 'QA', 'UAT'], description: 'Select test environment')
        choice(name: 'BROWSER', choices: ['chromium', 'firefox', 'webkit'], description: 'Select browser')
        string(name: 'TAGS', defaultValue: '@smoke', description: 'Cucumber tags, for example @smoke or @login')
        booleanParam(name: 'HEADLESS', defaultValue: true, description: 'Run browser in headless mode')
        booleanParam(name: 'PARALLEL', defaultValue: false, description: 'Run scenarios in parallel')
        choice(name: 'WORKERS', choices: ['1', '2', '3', '4'], description: 'Number of parallel workers')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'call npm ci'
                bat 'call npx playwright install'
            }
        }

        stage('Environment Check') {
            steps {
                bat '''
                    echo Current directory:
                    cd
                    echo Node version:
                    node --version
                    echo NPM version:
                    npm --version
                    echo Cucumber version:
                    call npx cucumber-js --version
                '''
            }
        }

        stage('Clean Previous Report') {
            steps {
                bat '''
                    if not exist "reports" mkdir "reports"
                    if exist "reports\\cucumber-report.html" del /f /q "reports\\cucumber-report.html"
                '''
            }
        }

        stage('Run Cucumber Tests') {
            steps {
                script {
                    def workers = params.PARALLEL ? params.WORKERS : '1'

                    withEnv([
                        "TEST_ENV=${params.TEST_ENV}",
                        "BROWSER=${params.BROWSER}",
                        "HEADLESS=${params.HEADLESS}",
                        "WORKERS=${workers}"
                    ]) {
                        bat """
                            call npx cucumber-js --tags "${params.TAGS}" --parallel ${workers} --format progress --format html:reports/cucumber-report.html
                        """
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                if (fileExists('reports/cucumber-report.html')) {
                    publishHTML(target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'reports',
                        reportFiles: 'cucumber-report.html',
                        reportName: 'Test report',
                        reportTitles: 'Playwright Cucumber Test Report'
                    ])
                    echo "Open the 'Test report' link on this build page."
                } else {
                    echo 'Cucumber HTML report was not generated.'
                }
            }
        }

        success {
            echo 'Cucumber test execution passed.'
        }

        failure {
            echo 'Cucumber test execution failed. Check the Console Output and the Test report link, if available.'
        }
    }
}