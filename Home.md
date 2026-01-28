Welcome to the cs2_navemesh wiki!

### 环境准备

由于point_script实体只能放入一个js文件，我们只有用rollup打包才能运行

1.首先需要安装yarn，进入[nodejs官网](https://nodejs.org/zh-cn)，下载并安装文件。

2.验证Yarn是否正确安装
```
    yarn --version
```
3.打开终端，进入scripts文件夹，输入以下命令下载rollup
```
    yarn add rollup --dev
```
### 如何使用
1.确认代码没问题后，在终端中输入以下代码打包文件
```
    yarn rollup --config
```

2.在hammer中放入一个point_script实体，文件路径为scripts\output\main.js