pipeline {
  agent { label 'st-docker' }
  stages {
    stage('Maven Tests') {
      steps {
        script {
          if (env.SMART_TESTS_ENABLED == 'true') {
            withSmartTests {
              sh '''
                which smart-tests && smart-tests --version
                echo "BASE=$SMART_TESTS_BASE_URL"
                smart-tests subset --from-jenkins --target 80% maven src/test/java > filter.txt
                cat filter.txt
                mvn test -Dtest=$(paste -sd, filter.txt)
              '''
            }
          } else {
            sh 'mvn test'
          }
        }
      }
    }
  }
  post {
    always {
      junit testResults: 'target/surefire-reports/*.xml'
    }
  }
}
