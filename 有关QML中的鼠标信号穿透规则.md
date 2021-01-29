
默认条件下`onClicked`是可以穿透的。如果设置`propagateComposedEvents=false`,则`onClicked`不可穿透。 `onDoubelClicked`同理。             
想要穿透`onPressed`、`onRelesed`，需要在`onPressed`中添加`mouse.accepted=false`,例如：
> MouseArea{                   
>      onPressed: {                 
>                 mouse.accepted=false                         
>             }                        
>         }                     
![](https://github.com/guogeWS/tools/blob/main/wiki/%E9%BC%A0%E6%A0%87%E7%A9%BF%E9%80%8F.png)