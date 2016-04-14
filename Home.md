# Welcome to the notes wiki!

### Adding multiple branches to build in teamcity
![](https://cloud.githubusercontent.com/assets/2645600/14542017/c77db138-025a-11e6-85d8-a60d58fe1b00.png)

* In the Build setup use MSBuild and pass the parameters to use dynamic branch name
`
/p:CodeBranch=%teamcity.build.branch%;DeploymentRoot=E:\topublish\
`