1.在工程文件.pro中添加LIBS+=-Lxx和LIBS+=-lxx可以指定动态库和静态库链接文件和路径，例如 `LIBS+=-L/usr/bin -ldl` 可以指定在/usr/bin目录下检索libdl.so动态库文件。    
2.在工程文件.pro中添加QMAKE_RPATHDIR+=xxx可以额外指定动态库的搜索路径，例如 `QMAKE_RPATHDIR+=/usr/bin` ,在链接时就会使用-rpath,/usr/bin。       
3.环境变量中添加LD_LIBRARY_PATH+=指定的动态库搜索路径。       
4.ubuntu下，配置环境变量文件 /etc/profile。                      