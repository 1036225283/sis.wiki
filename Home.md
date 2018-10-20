# 项目介绍

SIS 意思是 sql is service
手写sql，每一个sql都有一个serviceName,在程序中，根据serviceName进行调用即可

# 工作原理
### 1.serviceName : SELECT * FROM tbUser WHERE lUserId = '{lUserId}';
### 2.转换为预编译：SELECT * FROM tbUser WHERE lUserId = ?;
### 3.调用jdbc执行sql语句

