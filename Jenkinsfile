def registry = 'https://satishk.jfrog.io'
def imageName = 'satishk.jfrog.io/satish-docker-local/sample_app'
def version = '2.1.2'
def app

pipeline {
    agent {
        node {
            label 'maven-build'
        }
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

        stage('Jar Publish') {
            steps {
                script {
                    echo '<--------------- Jar Publish Started --------------->'

                    def server = Artifactory.newServer(
                        url: "${registry}/artifactory",
                        credentialsId: 'jfrog_cred'
                    )

                    def properties = "buildid=${env.BUILD_ID},commitid=${env.GIT_COMMIT ?: 'unknown'}"

                    def uploadSpec = """{
                      "files": [
                        {
                          "pattern": "jarstaging/(*)",
                          "target": "maven-libs-release-local/{1}",
                          "flat": "false",
                          "props": "${properties}",
                          "exclusions": ["*.sha1", "*.md5"]
                        }
                      ]
                    }"""

                    def buildInfo = server.upload(uploadSpec)
                    buildInfo.env.collect()
                    server.publishBuildInfo(buildInfo)

                    echo '<--------------- Jar Publish Ended --------------->'
                }
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    echo '<--------------- Docker Build Started --------------->'
                    app = docker.build("${imageName}:${version}")
                    echo '<--------------- Docker Build Ended --------------->'
                }
            }
        }

        stage('Docker Publish') {
            steps {
                script {
                    echo '<--------------- Docker Publish Started --------------->'

                    docker.withRegistry(registry, 'jfrog_cred') {
                        app.push()
                    }

                    echo '<--------------- Docker Publish Ended --------------->'
                }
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
