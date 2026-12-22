@Library('jenkins-shared-libs') _
def config = [ appName: 'lti-attendance',
               podName: 'java-11-maven-3.8.8.yaml',
               containerName: 'jdk-11-maven',
               testEnv: 'lti',
               runSonar: true
             ]
javaPipeline(config)
