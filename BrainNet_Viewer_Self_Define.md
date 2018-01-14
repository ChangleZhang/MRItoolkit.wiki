### 通过自定义脑区信息，我们可以在BrainNet Viewer中显示我们需要的图像
[BrainNet Viewer](https://www.nitrc.org/projects/bnv/)是一款高精度，操作方便的脑网络绘制工具。通过定义脑区节点在MNI空间下的坐标信息，然后结合脑区之间的连通关系矩阵，加载surface信息和ROI体积信息，实现图像绘制。
这里，为了自定义我们的脑区信息，需要计算图谱中的脑区坐标。坐标计算公式为：<br>
`x=co_x-91;
y=co_y-125;
z=co_z-72;`
<br>其中co_x,y,z为物理重心，而91,125和72为x,y,z的MNI坐标中心。二者相减可以得到坐标相对值。<br>
[计算代码](https://github.com/ChangleZhang/MRItoolkit/blob/master/BrainNet/ROI_coordinate_cal.m)。通过修改filename即可计算不同的图谱。<br>
[这里](https://github.com/ChangleZhang/MRItoolkit/tree/master/BrainNet/JHU_level3_m2_52)为大家给出一个JHU图谱中M2的level3下52个脑区的节点定义，感兴趣的同学可以放入BNV中测试一下效果。
