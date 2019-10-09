# Welcome to the TERSI-labelmkr wiki!<br>
<br><br>
# 功能界面：<br>
该软件界面无菜单，分左中右三部分。<br>
该软件原先设计的是用来标注的，且标注模式是左键画矩形，右键画点，生成图片对应的xml标注文件。<br>
如果想标注矩形做CNN训练，可使用[labelImg工具](https://github.com/tzutalin/labelImg)。<br>
<br>

左：<br>
功能按钮：<br>
1.open: 打开一个图片文件<br>
2.open dir: 打开一个目录中的图片列表<br>
3.change save dir: 确定标注文件的存储目录<br>
4.next image: 展示下一张图片<br>
5.prev image: 展示上一张图片<br>
6.verify image: 确定标注完成，将标注信息写入标注文件<br>
7.test label: 测试当前图片的标注信息情况（若在标注文件存储目录中找不到标注文件，不会显示标注信息）<br>
8.test sample: 测试当下目录中图片列表中图片的标注信息情况（标注信息显示同7）<br>
9.delete img: 直接彻底删除当前图片<br>
10.crop and save: 截取图片部分内容并保存<br>
11.clear: 清理画布，你之前的矩形和点标注会清除<br>
<br>
中：<br>
图片展示画布，标注时的画布，供你标注<br>
<br>
右：<br>
图片列表展示<br>
<br>
# 快捷键：<br>
open: Ctrl+O<br>
open dir: Ctrl+u<br>
change save dir: Ctrl+r<br>
open next image: d<br>
open prev image: a<br>
verify image: whitespace<br>
test label: t<br>
test sample: s  查看下一个图片的标注信息：Enter<br>
delete img: Delete <br>
crop and save: c<br>
clear: e<br>
<br>
# 命令行使用：<br>
以exe文件举例(若是使用python文件在命令行中运行，我想你一定会）：<br>
```bash
"TERSI-labelmkr.exe路径名" ?.png #打开单个图片文件
"TERSI-labelmkr.exe路径名" ?.png ?.jpg ?.gif ... #一次打开多个图片文件
"TERSI-labelmkr.exe路径名" dirname #打开某目录下的所有图片文件
```<br>
<br>
# 其他技巧：<br>
1. 若画布中的图片过大，在标注时你可按Alt键加鼠标滚轮左右移动，鼠标滚轮进行上下移动。