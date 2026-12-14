pipeline{
  agent any
  stages{
    stage('checking source code'){
      steps{
        echo 'cheching source code'
        checkout scm
      }
    }
    stage('build and execute'){
      steps{
        echo 'crunning app.py'
        bat 'python app.py'
      }
    }
    stage('checking code stability'){
      steps{
        bat 'echo "script created succesfully"'
      }
    }
  }
  post{
    success{
      echo 'success'
    }
    failure{
      echo 'failed'
    }
  }
}
    
