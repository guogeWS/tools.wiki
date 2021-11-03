1.运行状态查询指令 `tegrastats`，可以查看当前GPU的运行状态，相关资料参考https://docs.nvidia.com/jetson/l4t/index.html#page/Tegra%2520Linux%2520Driver%2520Package%2520Development%2520Guide%2FAppendixTegraStats.html%23wwpID0E4HA          
2.为了构建Qt的时候合力调用显卡驱动，必须安装以下的es2库文件          
sudo apt-get install libglfw3-dev mesa-utils freeglut3-dev libgl1-mesa-dev libglu1-mesa-dev libgles2-mesa libgles2-mesa-deb libgles2-mesa-dev