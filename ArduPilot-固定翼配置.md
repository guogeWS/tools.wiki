## 连线
### 标准固定翼连线方式
1.通道1：副翼；通道2：升降舵；通道3：油门；通道4：方向舵；     
2.两个副翼和两个升降舵通过Y线连接
3.更加详细的设置参考页面 https://ardupilot.org/plane/docs/servo-functions.html      
## 传感器设置
### 空速计校准设置
1.在飞前执行MAV_CMD_PREFLIGHT_CALIBRATION动作中的气压计飞前校准Ground Pressure(bitmask为3)设置为1，参考MavLink手册   
2.最好进行一次自动校准，在自动校准前设置参数ARSPD_AUTOCAL=1，然后手动飞行最少5分钟，校准值ARSPD_RATIO每两分钟更新一次，降落后设置参数ARSPD_AUTOCAL=0，保存校准值。   
3.空速计设置，设置ARSPD_BUS=1（外置I2C总线）
