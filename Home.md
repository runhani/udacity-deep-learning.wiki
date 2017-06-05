
## CNN
|Name|Input Dimension|Filter Dimension|Output Dimension|Number of Filters|Link|
|---|---|---|---|---|---|
|2d filter|(224,224)|(3,3)|(224,224)|1|[Sobel](https://en.wikipedia.org/wiki/Sobel_operator)|
|2d conv|(224,224,3)|(3,3,3)|(224,224)|64|[VGG](https://arxiv.org/abs/1409.1556)|
||(224,224,64)|(3,3,64)|(224,224)|128|[VGG](https://arxiv.org/abs/1409.1556)|
||(112,112,128)|(3,3,128)|(112,112)|256|[VGG](https://arxiv.org/abs/1409.1556)|
|1x1 conv|(224,224,64)|(1,1,64)|(224,224)|32|[VGG](https://arxiv.org/abs/1409.1556)|
|3d conv|(112,112,3,16)|(3,3,3,16)|(112,112,16)|64|[C3D](http://vlg.cs.dartmouth.edu/c3d/c3d_video.pdf)|
|MobileNets conv|1|||||
