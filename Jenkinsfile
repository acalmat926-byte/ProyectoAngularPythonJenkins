// Funciona tanto en Multibranch (BRANCH_NAME) como en Pipeline desde SCM (GIT_BRANCH)
def esMain() {
    def rama = env.BRANCH_NAME ?: env.GIT_BRANCH ?: ''
    return rama in ['main', 'origin/main']
}

pipeline {
    agent any

    environment {
        PY_HOST  = 'deploy@srv-python'
        WEB_HOST = 'deploy@srv-angular'
        PY_DIR   = '/opt/miapp-backend'
        WEB_DIR  = '/var/www/miapp'
        SSH_OPTS = '-o StrictHostKeyChecking=no'
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Backend: dependencias') {
            steps {
                dir('backend') {
                    sh '''
                     ls -l
                    '''
                }
            }
        }

        stage('Backend: lint') {
            steps {
                dir('backend') {
                    sh 'ls -l'
                }
            }
        }

        stage('Backend: tests') {
            steps {
                dir('backend') {
                    sh 'ls -l'
                }
            }
            post { always { junit 'backend/report.xml' } }
        }

        stage('Frontend: dependencias') {
            steps {
                // Con package-lock.json commiteado, cambiar por: npm ci
                dir('frontend') { sh 'ls -l' }
            }
        }

        stage('Frontend: tests') {
            steps {
                dir('frontend') {
                    sh 'ls -l'
                }
            }
        }

        stage('Frontend: build') {
            steps {
                dir('frontend') { sh 'ls -l' }
            }
        }

        stage('Deploy backend') {
            steps {
                dir('frontend') { sh 'ls -l' }
            }
        }

        stage('Deploy frontend') {
            steps {
                dir('frontend') { sh 'ls -l' }
            }
        }

        stage('Smoke test') {
            steps {
                dir('frontend') { sh 'ls -l' }
            }
        }
    }

    post {
        success { echo 'Despliegue correcto' }
        failure { echo 'El pipeline ha fallado' }
        // Ampliación para los alumnos: enviar aquí una notificación (mail, Slack, Discord...)
    }
}
