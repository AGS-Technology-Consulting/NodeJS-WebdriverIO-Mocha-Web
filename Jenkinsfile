/**
 * Jenkins Pipeline for WebdriverIO-Mocha Framework
 * Professional CI/CD pipeline with API integration
 * @author Pravin Gamit - Senior QA Automation Engineer
 */

pipeline {
    agent any
    
    parameters {
        choice(
            name: 'BROWSER',
            choices: ['chrome', 'firefox', 'edge'],
            description: 'Browser to run tests'
        )
        choice(
            name: 'ENVIRONMENT',
            choices: ['qa', 'staging', 'prod'],
            description: 'Test environment'
        )
        choice(
            name: 'MAX_INSTANCES',
            choices: ['1', '3', '5', '10'],
            description: 'Number of parallel instances'
        )
        booleanParam(
            name: 'HEADLESS',
            defaultValue: true,
            description: 'Run tests in headless mode'
        )
    }
    
    environment {
        // API Configuration
        API_BASE_URL = 'https://unsobering-maribeth-hokey.ngrok-free.dev'
        API_TOKEN = credentials('api-token')
        ORG_ID = '374060a8-925c-49aa-8495-8a823949f3e0'
        CREATED_BY = 'c9279b2d-701c-48eb-9122-fbeae465771c'
        
        // Test Configuration
        BASE_URL = 'https://www.saucedemo.com'
        TEST_ENV = "${params.ENVIRONMENT}"
        BROWSER = "${params.BROWSER}"
        MAX_INSTANCES = "${params.MAX_INSTANCES}"
        HEADLESS = "${params.HEADLESS}"
        
        // Node Configuration
        NODE_ENV = 'test'
        
        // Paths
        WORKSPACE_DIR = "${WORKSPACE}"
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '30'))
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
    }
    
    stages {
        stage('📋 Setup') {
            steps {
                script {
                    echo '═══════════════════════════════════════════════════════════'
                    echo '🚀 WebdriverIO-Mocha Professional Framework'
                    echo '═══════════════════════════════════════════════════════════'
                    echo "📅 Date: ${new Date()}"
                    echo "🏗️  Build: #${BUILD_NUMBER}"
                    echo "🌿 Branch: ${GIT_BRANCH}"
                    echo "💻 Browser: ${BROWSER}"
                    echo "🌍 Environment: ${TEST_ENV}"
                    echo "🏃 Max Instances: ${MAX_INSTANCES}"
                    echo "🎯 Headless: ${HEADLESS}"
                    echo '═══════════════════════════════════════════════════════════'
                }
            }
        }
        
        stage('🧹 Clean Workspace') {
            steps {
                echo '🧹 Cleaning previous build artifacts...'
                sh '''
                    rm -rf node_modules
                    rm -rf .wdio-results
                    rm -rf allure-results
                    rm -rf allure-report
                    rm -rf screenshots
                    echo "✅ Workspace cleaned"
                '''
            }
        }
        
        stage('📦 Install Dependencies') {
            steps {
                echo '📦 Installing npm dependencies...'
                sh '''
                    npm install
                    echo "✅ Dependencies installed"
                '''
            }
        }
        
        stage('🧪 Run Tests') {
            steps {
                echo '🧪 Running WebdriverIO-Mocha tests...'
                script {
                    try {
                        sh 'npm test'
                    } catch (Exception e) {
                        echo "⚠️  Some tests failed, but continuing to generate reports"
                        currentBuild.result = 'UNSTABLE'
                    }
                }
            }
        }
        
        stage('📊 Generate Reports') {
            steps {
                echo '📊 Generating Allure reports...'
                script {
                    try {
                        sh '''
                            npm run report || echo "⚠️  Report generation had issues"
                        '''
                    } catch (Exception e) {
                        echo "⚠️  Could not generate Allure report: ${e.message}"
                    }
                }
            }
        }
        
        stage('📈 Publish Results') {
            steps {
                echo '📈 Publishing test results...'
                script {
                    // Publish Allure Report
                    try {
                        allure([
                            includeProperties: false,
                            jdk: '',
                            properties: [],
                            reportBuildPolicy: 'ALWAYS',
                            results: [[path: 'allure-results']]
                        ])
                        echo "✅ Allure report published"
                    } catch (Exception e) {
                        echo "⚠️  Could not publish Allure report: ${e.message}"
                    }
                    
                    // Archive artifacts
                    archiveArtifacts artifacts: 'screenshots/*.png', allowEmptyArchive: true
                    archiveArtifacts artifacts: '.wdio-results/*.json', allowEmptyArchive: true
                }
            }
        }
    }
    
    post {
        always {
            echo '🧹 Cleaning up...'
            cleanWs(
                deleteDirs: true,
                patterns: [
                    [pattern: 'node_modules', type: 'INCLUDE']
                ]
            )
        }
        
        success {
            script {
                echo '═══════════════════════════════════════════════════════════'
                echo '✅ Pipeline Completed Successfully'
                echo '═══════════════════════════════════════════════════════════'
            }
        }
        
        failure {
            script {
                echo '═══════════════════════════════════════════════════════════'
                echo '❌ Pipeline Failed'
                echo '═══════════════════════════════════════════════════════════'
            }
        }
        
        unstable {
            script {
                echo '═══════════════════════════════════════════════════════════'
                echo '⚠️  Pipeline Unstable - Some Tests Failed'
                echo '═══════════════════════════════════════════════════════════'
            }
        }
    }
}
