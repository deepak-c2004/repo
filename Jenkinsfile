pipeline {
  agent any

  triggers { githubPush() }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Run Python') {
      steps {
        sh 'python3 cal.py | tee build.log'
      }
    }
  }

  post {
    always {
      script {
        def tailLog = sh(script: "test -f build.log && tail -n 200 build.log || echo 'No build.log found'", returnStdout: true).trim()

        emailext(
          to: 'deepakc742004@gmail.com',
          subject: "Jenkins Build: ${env.JOB_NAME} #${env.BUILD_NUMBER} (${currentBuild.currentResult})",
          body: """Hi Deepak,

Result: ${currentBuild.currentResult}
Job: ${env.JOB_NAME}
Build: #${env.BUILD_NUMBER}
URL: ${env.BUILD_URL}

--- Output ---
${tailLog}
""",
          attachLog: true
        )
      }
    }
  }
}
