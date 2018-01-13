通过融合T1结构图像信息与DTI图像信息便可以构建任意分割粒度等级下脑网络的连通矩阵，从而应用图论分析以期获得能够作为疾病指示物的生理特征。
# 基于BrainLabel云平台或MRICloud的T1图像分割技术
通过利用[BrainLabel云平台](http://brainlabel.org/)或[MRICloud](https://braingps.mricloud.org/)可以实现对T1图像的脑区定义，具体的操作方法请参考各自网站提供的manual，这里不再赘述。<br>
<br>分割好的图像中包含原始T1图像，MNI空间下的T1图像，原始空间下level1的分割结果，MNI空间下level1的分割结果，原始空间下level5的分割结果，MNI空间下level5的分割结果。同时，根据选择图谱的不同，可以分为M1 286脑区或M2 283脑区。<br>
# 基于PANDA软件的DTI图像预处理
[PANDA](https://www.nitrc.org/projects/panda/)是由北师大研究团队开发的一款自动化DTI图像分析系统，依赖于psom多任务工具包和fsl软件源，可以在基于Unix开发的系统中（如Linux, MacOS）运行。以Linux系统为例，按照PANDA软件所提供的manual完成安装，需要在Linux系统中安装matlab及fsl，fsl需要配置环境变量，可以参考[这篇博客](http://blog.csdn.net/alpha_leemc/article/details/51037229)对fsl进行安装和配置。<br>
按照PANDA提供的manual，