pipeline {
  agent {
    kubernetes {
      yaml '''
        apiVersion: v1
        kind: Pod
        spec:
          hostAliases:
            - ip: "192.168.65.254"
              hostnames: ["host.docker.internal"]
          containers:
            - name: jnlp
              image: local/agent-smart-tests:3
              imagePullPolicy: IfNotPresent
              volumeMounts:
                - name: maven-cache
                  mountPath: /home/jenkins/.m2
          volumes:
            - name: maven-cache
              persistentVolumeClaim:
                claimName: maven-cache
      '''
    }
  }
  stages {
    stage('Maven Tests (Smart Tests subset)') {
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
