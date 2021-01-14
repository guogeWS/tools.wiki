`find / -name filename`        在根目录里面搜索文件名为filename的文件。                                 
`find /etc -name *s*`          在目录里面搜索带有s的文件。                                   
`find /etc -name *S`           在目录里面搜索以s结尾的文件。                      
`find /etc -name s*`           在目录里面搜索以s开头的文件。                      
`find / -amin -10`             在系统中搜索最后10分钟访问的文件。                   
`find / -atime -2`             查找在系统中最后48小时访问的文件。                      
`find / -empty`                查找在系统中为空的文件或者是文件夹。                  
`find / -group groupname`      查找在系统中属于groupname的文件。               
`find / -mmin -5`              查找在系统中最后5分钟修改过的文件。                   
`find / -mtime -1`             查找在系统中最后24小时修改过的文件。                  
`find / -nouser`               查找在系统中属于费用户的文件。            
`find / -user username`        查找在系统中属于username的文件。     
`find / -ctime -1`             查找在系统中最后24小时被改变状态的文件。   
`find / -fstype type`          查找在系统中文件类型为?的文件。   
`find / -user user1name -or -useruser2name`        查找在系统中属于user1name或着属于user2name的文件。             
`find / -user user1name -and -user2name`          在系统中查找既属于user1name又属于user2name用户的文件。           