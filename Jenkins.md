
### Usage of Security Credentials plugin (withCredentials) in Pipeline Jobs:

Reference:
https://www.jenkins.io/doc/pipeline/steps/credentials-binding/



  * Credential of type/kind: Token



```
  stage("Create Docker image") {
      steps {
      withCredentials([string(credentialsId: 'ram-dockerhub-login', variable: 'TOKEN')]) {
      
              sh '''
                sudo docker build -t oshokumar/appointme-admin-api:latest .
                sudo docker login -u oshokumar -p ${TOKEN}
                sudo docker push oshokumar/appointme-admin-api:latest
                
                '''
		}
            }

```

Here, the Global credential of kind/type "Secret Text"  is used to provide credentials to the Docker login in the above example. 


 * An example that uses Nexus as a Docker Repo with "Username with Password":

```
stage("Docker build & push") {
            steps {
              withCredentials([usernamePassword(credentialsId: 'nexus-secret', passwordVariable: 'pass', usernameVariable: 'user')]) {
                sh """ 
                  
                  sudo docker build -t 34.122.223.20:8082/appoint-api:${BUILD_NUMBER} .
                  sudo docker login  -u ${user} -p ${pass} 34.122.223.20:8082
                  sudo docker push 34.122.223.20:8082/appoint-api:${BUILD_NUMBER}
                """
              }              
            }
          } 

```

Here, it uses the credential of type/kind as "Username with Password" and the required parameters are passed accordingly to the plugin "withCredentials".



* An example with "File" type/kind:

```
node {
  withCredentials([file(credentialsId: 'secret', variable: 'FILE')]) {
    dir('subdir') {
      sh 'use $FILE'
    }
  }
}

```


