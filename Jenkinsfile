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
                publishHTML(target: [reportDir: 'reportes-seguridad', reportFiles: 'osv-report.html',
                    reportName: 'OSV-Scanner', allowMissing: true, alwaysLinkToLastBuild: true, keepAll: true])
            }
        }

        stage('Deploy') {
            steps {
                echo 'ETAPA 6: DEPLOY EN ENTORNO DE PRUEBA'
                sh '''
                    docker build -f Dockerfile.app -t flask-dso:latest .
                    docker rm -f flask-dso || true
                    docker run -d --name flask-dso --network red-dso -p 5000:5000 flask-dso:latest

                    for i in $(seq 1 30); do
                        if curl -sf "http://flask-dso:5000/hello?name=deploy"; then
                            echo ""
                            echo "Aplicacion disponible en http://flask-dso:5000"
                            exit 0
                        fi
                        sleep 2
                    done

                    echo "ERROR: la aplicacion no respondio. Log del contenedor:"
                    docker logs flask-dso
                    exit 1
                '''
            }
        }

        stage('Security Test - OWASP ZAP') {
            steps {
                echo 'ETAPA 7: ANALISIS DINAMICO (OWASP ZAP)'
                sh '''
                    mkdir -p reportes-seguridad
                    docker pull zaproxy/zap-stable
                    docker run --rm --network red-dso \
                      -v jenkins_home:/zap/wrk:rw \
                      zaproxy/zap-stable zap-full-scan.py \
                      -t "http://flask-dso:5000/hello?name=test" \
                      -r "${WORKSPACE#/var/jenkins_home/}/reportes-seguridad/zap-report.html" \
                      -m 1 -I || true
                '''
                publishHTML(target: [reportDir: 'reportes-seguridad', reportFiles: 'zap-report.html',
                    reportName: 'OWASP ZAP', allowMissing: true, alwaysLinkToLastBuild: true, keepAll: true])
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
