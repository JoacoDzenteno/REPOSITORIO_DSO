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

        stage('Security Test - Dependency-Check') {
            steps {
                echo 'ETAPA 3: ANALISIS DE DEPENDENCIAS'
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
                archiveArtifacts artifacts: 'reportes-seguridad/*', allowEmptyArchive: true
            }
        }
    }

    post {
        success { echo 'PIPELINE COMPLETADO CORRECTAMENTE' }
        failure { echo 'ERROR EN LA EJECUCION DEL PIPELINE' }
    }
}
