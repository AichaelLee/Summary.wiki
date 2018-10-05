## windows

打开一个 cmd 窗口 使用cd命令切换到 redis目录 运行 

`redis-server.exe redis.windows.conf`
						
可以把 redis 的路径加到系统的Path环境变量里， redis.windows.conf 可以省略						
或者直接双击运行redis-server.exe						
						
测试：另启一个cmd窗口，原来的不要关闭，不然就无法访问服务端了。						
切换到redis目录下运行 

`redis-cli.exe -h 127.0.0.1 -p 6379` 

链接redis服务器  -h   hostname  -p 端口号 -a 密码	
					
设置键值对 `set myKey abc`		
				
取出键值对 `get myKey`   显示abc						
						
将RUN→run configuration→environment的URL改到本地						
value格式: redis://h:<密码>@<hostname>:<端口号>	 
    *代码中有  redisManager.setPassword(uri.getUserInfo().split(":")[1]);，所以密码不能为空	
						
设置密码						
`redis-cli.exe -h 127.0.0.1 -p 6379`          连接服务器	
					
`config set requirepass <密码>`                 设置密码	
					
`config get requirepass `                      查询密码，无权访问	
					
`auth password`                                 授权密码 	
					
`config get requirepass`                     查询密码，能看到设置的密码

mac关闭redis服务
`ps -ef | grep -i redis`
