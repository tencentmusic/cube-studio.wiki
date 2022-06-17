# 构建notebook镜像

需要构建新镜像并在生产上替换才能让用户使用新的notebook镜像。

jupyter镜像的构建在：https://github.com/tencentmusic/cube-studio/tree/master/images/jupyter-notebook

vscode镜像的构建在：https://github.com/tencentmusic/cube-studio/tree/master/images/theia


# 修改配置文件

config.py中 NOTEBOOK_IMAGES 变量为notebook可选镜像。更新此变量即可。