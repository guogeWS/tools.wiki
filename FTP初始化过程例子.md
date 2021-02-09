# 通过FTP命令获取文件列表，上传下载文件。
* "USER "+usrName+"\n";       //输入用户名       
* "PASS "+passWD+"\n";        //输入密码
* "PASV \n";                  //获取被动连接端口号
* analyzePortNum();           //解析被动连接的端口号
* connectDataLink();          //建立被动连接