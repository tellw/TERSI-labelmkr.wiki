Welcome to the TERSI-labelmkr wiki!

该软件界面无菜单，分左中右三部分。
该软件原先设计的是用来标注的，且标注模式是画一个矩形，然后点无数个点，生成图片对应的标注文件。
如果想标注矩形做CNN训练，请使用[labelImg工具](https://github.com/tzutalin/labelImg)。
标注方法：左键画矩形，右键画点

左：
功能按钮：
1.open: 打开一个图片文件
2.open dir: 打开一个目录中的图片列表
3.change save dir: 确定标注文件的存储目录
4.next image: 展示下一张图片
5.prev image: 展示上一张图片
6.verify image: 确定标注完成，将标注信息写入标注文件
7.test label: 测试当前图片的标注信息情况（若在标注文件存储目录中找不到标注文件，不会显示标注信息）
8.test sample: 测试当下目录中图片列表中图片的标注信息情况（标注信息显示同7）
9.delete img: 直接彻底删除当前图片

中：
图片展示画布，标注时的画布

右：
图片列表展示