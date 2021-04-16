1.Qml中可以使用同名的函数实现函数重载。在写模板组件时会方便很多。            
2.相对于PropertyAnimation，Animator可以在线程中执行，不会卡顿，但使用有很多限制，只能作为进度条使用。  
3.C++中delete未赋值的指针会出现问题，需要注意在删除前是否为NULL或已赋值。直接声明但未赋值的指针直接删除是有问题的。       
4.如果想要在linux系统下脱离界面运行程序，可以设置export QT_QPA_PLATFORM='offscreen'。    
               