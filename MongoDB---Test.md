

###  创建超级管理员
MongoDB 启动时使用 “--auth”来开启安全模式，首先先在非安全模式下创建管理员用户，之后再更改成安全模式启动。

db.createUser( {user: "dbmgr",pwd: "Muli1234",roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]});

```
> use admin
switched to db admin


> db.createUser( {user: "dbmgr",pwd: "Muli1234",roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]});
Successfully added user: {
	"user" : "dbmgr",
	"roles" : [
		{
			"role" : "userAdminAnyDatabase",
			"db" : "admin"
		}
	]
}
> show users;
{
	"_id" : "test.dbmgr",
	"user" : "dbmgr",
	"db" : "test",
	"roles" : [
		{
			"role" : "userAdminAnyDatabase",
			"db" : "admin"
		}
	],
	"mechanisms" : [
		"SCRAM-SHA-1",
		"SCRAM-SHA-256"
	]
}
>
```

待验证：
如果 MongoDB 开启了权限模式，并且某一个数据库没有任何用户时，在不验证权限的情况下，可以创建一个用户，当继续创建第二个用户时，会返回错误，若想继续创建用户则必须登录,并且要先进入admin数据库。
```

#### 验证账号密码

```
> db.auth('dbmgr','Muli1234');
1
> db.auth('dbmgr','Muli12342');
Error: Authentication failed.
0
```


## 创建用户
```
db.createUser({user:'test1',pwd:'test1',roles:[{role:'readWrite',db:'ta'}]})
```

roles角色官网中分为built-in roles and user-defined roles
Built-In Roles（内置角色）：
1. 数据库用户角色：read、readWrite;
2. 数据库管理角色：dbAdmin、dbOwner、userAdmin；
3. 集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager；
4. 备份恢复角色：backup、restore；
5. 所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase
6. 超级用户角色：root  
// 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase）


内建的角色 
数据库用户角色：read、readWrite; 
数据库管理角色：dbAdmin、dbOwner、userAdmin； 
集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager； 
备份恢复角色：backup、restore； 
所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase 
超级用户角色：root // 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase） 
内部角色：__system 
角色说明： 
Read：允许用户读取指定数据库 
readWrite：允许用户读写指定数据库 
dbAdmin：允许用户在指定数据库中执行管理函数，如索引创建、删除，查看统计或访问system.profile 
userAdmin：允许用户向system.users集合写入，可以找指定数据库里创建、删除和管理用户 
clusterAdmin：只在admin数据库中可用，赋予用户所有分片和复制集相关函数的管理权限。 
readAnyDatabase：只在admin数据库中可用，赋予用户所有数据库的读权限 
readWriteAnyDatabase：只在admin数据库中可用，赋予用户所有数据库的读写权限 
userAdminAnyDatabase：只在admin数据库中可用，赋予用户所有数据库的userAdmin权限 
dbAdminAnyDatabase：只在admin数据库中可用，赋予用户所有数据库的dbAdmin权限。 
root：只在admin数据库中可用。超级账号，超级权限


db.createUser( {user: "rw",pwd: "test1234",roles: [ { role: "readWrite", db: "tong" } ]});


db.inventory.ensureIndex({"tags":1}, {background:true});


tdsql-dxoqj643
10.0.8.197
db-os-dev-oss
