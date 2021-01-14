1.新建qmldir文件，使用"Module 模组名称"声明模组的名字，之后可以在qml文件中添加"Import 模组名称"，使用包含的模组文件，例如 "Module Tools"     
2.qmldir文件要与相应的qml模组文件要在同一文件夹下，同时文件夹的名称与模组名称相同。可以使用qrc资源管理文件来将需要的文件组织在同一目录下。      
3.在qmldir文件中，以"模组名称 主版本号.子版本号 文件名称"的形式管理模式，如"TestModule  1.0 TestModule.qml"。     
4.为了能够找到模组文件，需要在qml管理器engine中添加模组文件的路径，使用addImportPath("文件路径")函数来添加文件路径。      
5.也需要在pro文件中添加模组文件的位置 使用INCLUDEPATH + ="文件路径"。           