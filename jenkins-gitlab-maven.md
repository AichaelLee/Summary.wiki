Error: java.io.IOException: Cannot run program “sh”
For Windows slave, please use Execute Windows batch command.
For Unix-like slave like linux or Mac, Execute shell is the option.
最终实现，当pull request经过验证合并后，通过webhook会触发事件，通知jenkins自动下载相应分支的source进行构建，构建成功后通过deploy to container插件发布到tomcat,完成初步的构建
～ TODO 🥇 
1.与相关测试框架的集成，如selnum等
2.测试环境和开发环境下的数据库之间的同步问题