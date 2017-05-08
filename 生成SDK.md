<!-- TOC -->

- [生成JAVA SDK](#生成java-sdk)
    - [生成SDK源码文件](#生成sdk源码文件)
    - [编译SDK源码](#编译sdk源码)
    - [生成Integreation Test使用的ApiHelper.groovy](#生成integreation-test使用的apihelpergroovy)
    - [重新编译整个源码](#重新编译整个源码)
- [生成Python SDK](#生成python-sdk)

<!-- /TOC -->

## 生成JAVA SDK

### 生成SDK源码文件

在源码目录运行命令:

```shell
./runMavenProfile sdk
```

命令会重新生成`sdk/`目录中的SDK源码文件。

### 编译SDK源码

```shell
cd sdk/
mvn -Dmaven.test.skip=true clean install
```

命令会重新编译新生成的SDK源码

### 生成Integreation Test使用的ApiHelper.groovy

重新编译SDK后，运行：

```shell
./runMavenProfile apihelper
```

命令根据新的SDK更新测试框架使用的ApiHelper.groovy文件

### 重新编译整个源码

```
mvn -Dmaven.test.skip=true clean install
```

重新编译后，整个ZStack环境就替换到最新的SDK了

## 生成Python SDK

在源码目录运行命令:

```shell
./runMavenProfile pysdk
```

Python的SDK文件会生成在`~/zssdk.py`