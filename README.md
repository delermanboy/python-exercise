[![Python 练习站 · 按知识点练习 · 重做错题 · 计时自测](showcase/cover.svg)](https://delermanboy.github.io/python-exercise/)

# Python 练习站

把 580 道 Python 练习组织成顺序刷题、专项复习和模拟考试。

**[↗ 在线体验](https://delermanboy.github.io/python-exercise/)**　 ·　 [界面预览](#界面预览)　 ·　 [本地运行](#本地运行)

## 从这里开始

先做一组顺序练习，遇到不确定的题就按 F 标记。回到错题本后可以筛选重做。答题时按 Ctrl + Enter 提交，左右方向键切题。

## 界面预览

| 练习概览 | 顺序刷题 |
| :---: | :---: |
| [![练习概览](showcase/detail.jpg)](showcase/detail.jpg) | [![顺序刷题](showcase/home.jpg)](showcase/home.jpg) |

## 本地运行

在仓库根目录启动一个静态文件服务器。

~~~sh
python -m http.server 8000
~~~

打开 [本地页面](http://localhost:8000/index.html)。入口文件为 [`index.html`](index.html)。
