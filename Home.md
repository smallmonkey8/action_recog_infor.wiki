**Welcome to the action_recog_infor wiki!**
# CVPR2018 Paper
**1.** **A Closer Look at Spatiotemporal Convolutions for Action Recognition**
Du Tran1, Heng Wang1, Lorenzo Torresani1,2, Jamie Ray1, Yann LeCun1, Manohar Paluri1
1Facebook Research 2Dartmouth College
{trandu,hengwang,torresani,jamieray,yann,mano}@fb.com
[paper](https://arxiv.org/pdf/1711.11248.pdf)

In this work, the authors empirically demonstrate the accuracy advantages of 3D CNNs over 2D CNNs within the framework of residual learning. Furthermore, they show that **factorizing of the 3D convolutional R(2+1)D** filters into separate spatial and temporal components yields significantly gains in accuracy.

From paper[1], one may postulate that temporal reasoning is not essential for accurate action recognition, because of the **strong action class information already contained in the static frames of a sequence.**

The rationale behind 3D design is that motion modeling is a low/mid-level operation that can be implemented via 3D convolutions in the early layers of a network. The second spatiotemporal variant is a > (2+1)D > convolutional block, which explicitly factorizes 3D convolution into two separate and successive operations, a 2D spatial convolution and a 1D temporal convolution.

![](https://github.com/smallmonkey8/action_recog_infor/blob/master/ResNet_block.png?raw=true)

The main contribution of this paper is to propose a reconstructed ResNet block for video, named as (2+1)D convolution. The 2D convolution is for spatial processing while the 1D convolution is for the time sequence. The test results show that (2+1)D has a relative better performance than traditional R3D within the same volume of parameters.

![](https://github.com/smallmonkey8/action_recog_infor/blob/master/2+1D.png?raw=true)

And the author also tried to use fine-tuning based on small numbers of frames per clip. for example, the base model is based on 8 frames/per clip, and 32 frames for fine tuning. It will achieve almost the same performance as training on 32 frames directly, but saving much time. 

Some experiments suggest that training on longer clips yields different (better) clip-level models, as the
filters learn longer-term temporal patterns.

[1] Z. Qiu, T. Yao, , and T. Mei. Learning spatio-temporal representation with pseudo-3d residual networks. In ICCV, 2017