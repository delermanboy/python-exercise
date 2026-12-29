[![Python 练习站 · 按知识点练习 · 重做错题 · 计时自测](showcase/cover.jpg)](https://delermanboy.github.io/python-exercise/)

# Python 练习站

580 道 Python 练习，支持顺序刷题、专项复习和模拟考试。

**[↗ 在线体验](https://delermanboy.github.io/python-exercise/)**　 ·　 [界面预览](#界面预览)　 ·　 [本地运行](#本地运行)

## 答题时可以少碰几次鼠标

| 快捷键 | 动作 |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | 提交答案 |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | 保存草稿 |
| <kbd>←</kbd> / <kbd>→</kbd> | 切换题目 |
| <kbd>F</kbd> | 标记重点 |
| <kbd>?</kbd> | 查看快捷键 |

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
