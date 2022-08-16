#Scripted pipeline(maven-web-application)

node{
 
 def mavenHome = tool name: "maven3.8.6"  
 
 stage('CheckOutCode')
 {
    git branch: 'development', credentialsId: 'e57b058a-88f0-4db0-a38e-e2abda4059b9', url: 'https://github.com/Rahulk218/maven-web-application.git'
 }
    
 stage('Build')
 {
    sh "${mavenHome}/bin/mvn clean package"
 }
    
 stage('SonarQubeReport') 
 {
    sh "${mavenHome}/bin/mvn clean sonar:sonar"
 }
    
 stage('NexusReport')
 {
    sh "${mavenHome}/bin/mvn clean deploy" 
 }
 
 stage('DeployApplicationIntoTomcat')
 {
    sshagent(['f92367db-46be-4eaa-ad9f-0c111c29f953']) {
     sh "scp -o StrictHostKeyChecking=no target/maven-web-application.war ec2-user@13.232.236.49:/opt/apache-tomcat-9.0.65/webapps/"
 } 
 }
 
 stage('SentEmailNotification')
 {
    emailext body: '''Build is Over!!


   Regards
   Rahul k
   7022099969''', subject: 'Build Over!!', to: 'rahulkgowda42@gmail.com' 
 }
}
