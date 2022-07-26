


### -- Issues with the default "jnlp" container used by Kubernetes plugin to launch an agent in Jenkins

   As long as not making any changes to the default Resource Requests/Limits to the container template [Available at "Manage Jenkins" -> "Manage Node & Clouds" -> "Configure Clouds" -> "Pod Templates" -> "Pod Template Details" -> "Advanced" ], it works well.  If you make changes to it and then execute any job, the slave/Agent pod is not getting created and it goes hanging forever. The reason for this is yet to be found.




### Work Around: Use "podTemplate" ; Generate it with required parameters from "Pipeline Syntax":

```
podTemplate(cloud: 'kubernetes', containers: [containerTemplate(args: '', command: '', image: 'jenkins/inbound-agent:latest', livenessProbe: containerLivenessProbe(execArgs: '', failureThreshold: 0, initialDelaySeconds: 0, periodSeconds: 0, successThreshold: 0, timeoutSeconds: 0), name: 'jnlp',resourceLimitCpu: '500m', resourceLimitEphemeralStorage: '', resourceLimitMemory: '1000Mi', resourceRequestCpu: '500m', resourceRequestEphemeralStorage: '', resourceRequestMemory: '1000Mi', workingDir: '/home/jenkins/agent')], namespace: 'jenkins') {
```

### The below simple pipeline job works fine when added to the above podTemplate:

```
podTemplate(cloud: 'kubernetes', containers: [containerTemplate(args: '', command: '', image: 'jenkins/inbound-agent:latest', livenessProbe: containerLivenessProbe(execArgs: '', failureThreshold: 0, initialDelaySeconds: 0, periodSeconds: 0, successThreshold: 0, timeoutSeconds: 0), name: 'jnlp',resourceLimitCpu: '500m', resourceLimitEphemeralStorage: '', resourceLimitMemory: '1000Mi', resourceRequestCpu: '500m', resourceRequestEphemeralStorage: '', resourceRequestMemory: '1000Mi', workingDir: '/home/jenkins/agent')], namespace: 'jenkins') 
{
 node(POD_LABEL) {
 stage('Get a Maven project') 
 {
   container('jnlp') 
  {
    stage('Shell Execution') 
    {
      sh '''
      echo "Hello! I am executing shell"
      '''
    }
  }
  }
}
}
```

### Example 2 : Pipeline job using SonarQube & gradle

Reference: https://github.com/q-uest/Notes-Jenkins/wiki/Jenkins-Pipeline-App-Job-with-Sonarqube-on-K8s-cluster
SCM Repo URL: https://github.com/q-uest/CICD_Java_gradle_application.git


```
podTemplate(cloud: 'kubernetes', containers: [containerTemplate(args: '', command: '', image: 'jenkins/inbound-agent:latest', livenessProbe: containerLivenessProbe(execArgs: '', failureThreshold: 0, initialDelaySeconds: 0, periodSeconds: 0, successThreshold: 0, timeoutSeconds: 0), name: 'jnlp', resourceLimitCpu: '500m', resourceLimitEphemeralStorage: '', resourceLimitMemory: '1000Mi', resourceRequestCpu: '500m', resourceRequestEphemeralStorage: '', resourceRequestMemory: '1000Mi', workingDir: '/home/jenkins/agent')], namespace: 'jenkins') 
{
    node(POD_LABEL) {
     stage("Pipeline job starts")
     {
        environment{
        VERSION = "${env.BUILD_ID}"
       }
       stage("checkout scm") {
        git branch: 'main', url: 'https://github.com/q-uest/CICD_Java_gradle_application'
        }
       stage("sonar uality check"){
            script{
                    withSonarQubeEnv(credentialsId: 'sonarqube-id') {
                            sh 'chmod +x ./gradlew'
                            sh './gradlew sonarqube'     
               }
                      def qg = waitForQualityGate()
                      if (qg.status != 'OK') {
                           error "Pipeline aborted due to quality gate failure: ${qg.status}"
                      }
                }  
            }
        
       }
    }
}

```