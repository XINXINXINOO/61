# Matplotlib子图与布局练习数据可视化网站

## 项目说明

这是一个基于HTML和CSS构建的数据可视化网站，展示了5个Matplotlib子图与布局练习的结果。

## 项目结构

```
数据可视化/
├── index.html              # 网站主页面
├── exercise1.png           # 练习1图表
├── exercise2.png           # 练习2图表
├── exercise3.png           # 练习3图表
├── exercise4.png           # 练习4图表
├── exercise5.png           # 练习5图表
├── matplotlib_exercises.py # 生成图表的Python代码
└── README.md              # 项目说明文件
```

## 部署说明

### 图片路径设置

网站部署时需要注意图片路径的设置，以下是不同部署环境下的配置方法：

#### 1. 本地直接打开

如果您直接在本地打开index.html文件，可以使用以下路径格式：

```html
<img src="exercise1.png" alt="练习1">
```

或

```html
<img src="./exercise1.png" alt="练习1">
```

#### 2. 根域名部署（如Cloudflare Pages）

如果您的网站部署在根域名下（如`https://yourdomain.com/`），可以使用根路径格式：

```html
<img src="/exercise1.png" alt="练习1">
```

#### 3. GitHub Pages项目仓库部署

如果您将网站作为GitHub项目仓库部署（如`https://username.github.io/repository-name/`），使用最简单的相对路径格式即可：

```html
<img src="exercise1.png" alt="练习1">
```

这种相对路径会自动根据当前HTML文件的位置查找图片，无需手动添加仓库名称，更加兼容各种部署环境。

## 修改图片路径

您可以根据自己的部署环境，修改index.html文件中的图片路径：

1. 打开index.html文件
2. 找到所有`<img src="..."`标签
3. 根据上述说明修改路径格式

## 生成图表

如果您需要重新生成图表，可以运行matplotlib_exercises.py脚本：

```bash
python matplotlib_exercises.py
```

这将生成exercise1.png到exercise5.png的图表文件。

## 技术栈

- HTML5
- CSS3
- Python 3
- Matplotlib
- NumPy

## 浏览器兼容性

网站支持所有现代浏览器，包括Chrome、Firefox、Safari和Edge。

## 许可证

本项目采用MIT许可证。