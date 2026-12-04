pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'ETAPA 1: BUILD'
                sh 'python3 -m py_compile hola.py app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'ETAPA 2: TEST'
                sh 'python3 -m unittest discover -v'
            }
        }

        stage('Analyze - SonarQube') {
            steps {
                echo 'ETAPA 3: ANALISIS ESTATICO (SonarQube)'
                script {
                    def scannerHome = tool 'SonarScanner-DSO'
                    withSonarQubeEnv('SonarQube-DSO') {
                        sh "\"${scannerHome}/bin/sonar-scanner\""
                    }
                }
            }
        }

        stage('Security Test - Dependency-Check') {
            steps {
                echo 'ETAPA 4: ANALISIS DE DEPENDENCIAS (OWASP Dependency-Check)'
                script {
                    def dcHome = tool 'dependency-check'
                    withEnv(["DC_HOME=${dcHome}"]) {
                        withCredentials([string(credentialsId: 'nvd-api-key', variable: 'NVD_API_KEY')]) {
                            sh '''
                                mkdir -p reportes-seguridad
                                "$DC_HOME/bin/dependency-check.sh" \
                                  --project "Actividad322 - Flask DSO" \
                                  --scan requirements.txt \
                                  --enableExperimental \
                                  --disableOssIndex \
                                  --format HTML --format XML \
                                  --out reportes-seguridad \
                                  --nvdApiKey "$NVD_API_KEY"
                            '''
                        }
                    }
                }
                dependencyCheckPublisher pattern: 'reportes-seguridad/dependency-check-report.xml'
            }
        }

        stage('Security Test - OSV-Scanner') {
            steps {
                echo 'ETAPA 5: ANALISIS DE DEPENDENCIAS (OSV-Scanner)'
                sh '''
                    mkdir -p .tools reportes-seguridad
                    if [ ! -x .tools/osv-scanner ]; then
                        curl -sSL -o .tools/osv-scanner https://github.com/google/osv-scanner/releases/latest/download/osv-scanner_linux_amd64
                        chmod +x .tools/osv-scanner
                    fi
                    .tools/osv-scanner --version
                    .tools/osv-scanner scan source --lockfile requirements.txt --format table || true
                    .tools/osv-scanner scan source --lockfile requirements.txt --format html --output reportes-seguridad/osv-report.html || true
                '''
                publishHTML(target: [
                    reportDir: 'reportes-seguridad',
                    reportFiles: 'osv-report.html',
                    reportName: 'OSV-Scanner',
                    allowMissing: true,
                    alwaysLinkToLastBuild: true,
                    keepAll: true
                ])
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'reportes-seguridad/*', allowEmptyArchive: true
        }
        success { echo 'PIPELINE COMPLETADO CORRECTAMENTE' }
        failure { echo 'ERROR EN LA EJECUCION DEL PIPELINE' }
    }
}
