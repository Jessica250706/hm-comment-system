# 点评项目

## 文件介绍

### 1. `hmdp.sql`

初始数据库。

p.s.需要使用5.7及以上的MySQL。

#### 1.1 导入过程

Step1）打开 `Navicat`，新建数据库 `hmdp`；

Step2）将 `hmdp.sql` 文件导入数据库 `hmdp`，成功导入后出现 11 张表。

### 2. `hm-dianping`

后端文件夹。

第一次成功运行后，在浏览器即可访问：http://localhost:8081/shop-type/list，若成功看到返回数据，则证明后端项目已成功部署。

### 3. `nginx-1.18.0`

已配置好的前端文件夹。

在其所在目录下打开一个CMD窗口，输入命令：

```shell
start nginx.exe
```

打开 `chrome` 浏览器，点击 `F12` 打开开发者工具，然后打开手机模式，接着访问：http://localhost:8080/，即可看到页面。