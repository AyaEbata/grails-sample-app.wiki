1. jenkins.warを使ってJenkinsを立ち上げる  
  `> java -jar jenkins.war`  
  localhost:8080にてJenkinsが立ち上がる  
  8080が使われていた場合、 `-httpPort=18080` をつけて起動

2. それなりにJenkinsの画面にたどり着けたら、  
  `新規ジョブ作成 > 「Enter an item name」を記入 > Pipelineを選択`  
  そしたら設定画面が出てくるので、  
  PipelineのDefinitionにて、「Pipeline script from SCM」を選択し、SCMで「Git」を選択し、それなりに情報を入れる

3. あっそうそう。Jenkinsfile作り忘れた。  
  ↑で指定したgithubリポジトリに `Jenkinsfile` という名前のファイルを作ってあげる  
  そんで以下を記入。

  ```Groovy
#!groovy

node {
    stage 'checkout'
    checkout scm

    stage 'test'
    sh './gradlew clean test'

    stage 'build'
    sh './gradlew build'

    stage 'archive'
    step([$class: 'ArtifactArchiver', artifacts: 'build/libs/*.jar', fingerprint: true])

    stage 'reports'
    step([$class: 'JUnitResultArchiver', testResults: 'build/test-results/*.xml'])
}
  ```

4. ビルド実行をする → 結果でる → 完成☆

GithubからのPipeline as codeでした。
