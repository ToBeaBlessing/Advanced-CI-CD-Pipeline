def registry = 'https://satishk.jfrog.io'
def imageName = 'satishk.jfrog.io/satish-docker-local/sample_app'
def version = '2.1.2'
def buildName = 'sample-app'
def buildNumber = "${env.BUILD_NUMBER}"

pipeline {
    agent {
        node {
            label 'maven-build'
        }
    }

    tools {
        jfrog 'jfrog-cli'
    }

    environment {
        JF_URL = 'https://satishk.jfrog.io'
        JF_CLI_SERVER_ID = 'jfrog-platform'
        JF_DOCKER_REPO = 'satish-docker-local'
    }

    stages {

        stage('Build') {
            steps {
                echo '----------- build started ----------'
                sh 'mvn clean package -DskipTests'
                echo '----------- build completed ----------'
            }
        }

        stage('Test') {
            steps {
                echo '----------- unit test started ----------'
                sh 'mvn test surefire-report:report'
                echo '----------- unit test completed ----------'
            }
        }

        stage('SonarCloud Analysis') {
            steps {
                withSonarQubeEnv('satish-sonarqube-server') {
                    sh """
                        mvn sonar:sonar \
                        -Dsonar.projectKey=ToBeaBlessing_Advanced-CI-CD-Pipeline \
                        -Dsonar.organization=tobeablessing \
                        -Dsonar.host.url=https://sonarcloud.io
                    """
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    timeout(time: 1, unit: 'HOURS') {
                        def qg = waitForQualityGate()
                        if (qg.status != 'OK') {
                            error "Pipeline aborted due to quality gate failure: ${qg.status}"
                        }
                    }
                }
            }
        }

        stage('Configure JFrog CLI') {
            steps {
                withCredentials([string(credentialsId: 'jfrog_cred', variable: 'JF_ACCESS_TOKEN')]) {
                    sh """
                        jf c add ${JF_CLI_SERVER_ID} \
                          --url=${JF_URL} \
                          --access-token=${JF_ACCESS_TOKEN} \
                          --interactive=false \
                          --overwrite=true

                        jf c use ${JF_CLI_SERVER_ID}
                        jf rt ping
                    """
                }
            }
        }

        stage('Jar Publish') {
            steps {
                script {
                    echo '<--------------- Jar Publish Started --------------->'

                    sh """
                        mkdir -p jarstaging
                        cp target/*.jar jarstaging/ || true

                        jf rt upload "jarstaging/*.jar" "maven-libs-release-local/" \
                          --server-id=${JF_CLI_SERVER_ID} \
                          --build-name=${buildName} \
                          --build-number=${buildNumber} \
                          --target-props="buildid=${env.BUILD_ID};commitid=${env.GIT_COMMIT ?: 'unknown'}"
                    """

                    echo '<--------------- Jar Publish Ended --------------->'
                }
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    echo '<--------------- Docker Build Started --------------->'
                    sh "docker build -t ${imageName}:${version} ."
                    echo '<--------------- Docker Build Ended --------------->'
                }
            }
        }

        stage('Docker Publish') {
            steps {
                script {
                    echo '<--------------- Docker Publish Started --------------->'

                    withCredentials([string(credentialsId: 'jfrog_cred', variable: 'JF_ACCESS_TOKEN')]) {
                        sh """
                            echo ${JF_ACCESS_TOKEN} | docker login satishk.jfrog.io -u your-jfrog-username --password-stdin
                            jf docker push ${imageName}:${version} ${JF_DOCKER_REPO} \
                              --server-id=${JF_CLI_SERVER_ID} \
                              --build-name=${buildName} \
                              --build-number=${buildNumber}
                        """
                    }

                    echo '<--------------- Docker Publish Ended --------------->'
                }
            }
        }

        stage('Publish Build Info') {
            steps {
                sh """
                    jf rt build-collect-env ${buildName} ${buildNumber}
                    jf rt build-publish ${buildName} ${buildNumber} --server-id=${JF_CLI_SERVER_ID}
                """
            }
        }

        stage('Deploy') {
            steps {
                script {
                    echo '<--------------- Helm Deploy Started --------------->'
                    sh 'helm upgrade --install sample-app sample-app-1.0.1'
                    echo '<--------------- Helm Deploy Ended --------------->'
                }
            }
        }
    }
}
