pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { git url: 'https://gitlab.com/<group>/<repo>.git', branch: 'master' }
        }
        stage('Test') {
            steps { sh 'mvn test' }
            post { always { junit '**/target/surefire-reports/*.xml' } }
        }
        stage('SonarQube') {
            steps { sh 'mvn sonar:sonar' }
        }
        stage('Build JAR') {
            steps { sh 'mvn -DskipTests package' }
        }
        stage('Build Image') {
            steps {
                script {
                    def img = docker.build("my-app:${env.BUILD_NUMBER}")
                    docker.withRegistry('http://<nexus-host>:8082', 'nexus-creds') {
                        img.push()
                    }
                }
            }
        }
        stage('Deploy to K8s') {
            steps { sh 'kubectl apply -f k8s/' }
        }
    }
    post { failure { mail to: 'dev-team@example.com', subject: "Build #${env.BUILD_NUMBER} failed", body: "Check Jenkins console." } }
}
