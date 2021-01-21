# 以frps为例：            
## 后台运行：                
`nohup ./frps -c frps.ini >/dev/null 2>&1 &`              
## 停止：
* 找到进程：  `ps -aux|grep frp| grep -v grep`  得到返回结果 `root      3600  0.1  0.1 110188  9484 pts/0    Sl   15:04   0:00 ./frpc -c ./frpc.ini`
* 杀死进程：  `kill -9 3600`