> 此wiki主要针对开发人员。首先感谢大家的支持，然后在使用过程中有任何问题欢迎issue反馈。<br/>
issue地址: https://github.com/startalkIM/startalk/issues

***

## 目录

* [简介](#简介)
  * [依赖库](#依赖库)
    * Qt
    * 其他第三方库
    * 核心库
* [Windows](#Windows)
  * [软件安装](#软件安装)
  * [编译](#编译)
  * [开发环境搭建](#开发环境搭建)
* [Linux](#Linux)
  * [软件安装](#软件安装)
  * [编译](#编译)
  * [开发环境搭建](#开发环境搭建)
* [MacOs](#MacOs)
  * [软件安装](#软件安装)
  * [编译](#编译)
  * [开发环境搭建](#开发环境搭建)

***

## 简介
StarTalk PC是依赖了C++以及C++库Qt实现的一个跨平台客户端。<br/>
* 编译工具使用CMake。<br/>
* 框架部分采用了多模块、低耦合的结构。逻辑插件与UI插件分离，并采用EventBus进行数据传输。
* socket采用了系统级别Api。

### 依赖库
#### Qt
主要是使用了Qt框架的UI部分，另外部分地方使用了Qt的Thread和Http组件。<br/>
Qt版本建议使用Qt5.9.6以及上，建议保持最新。<br/>
关于Qt库的安装将在下面各个平台的介绍中详细描述。<br/>
下载地址: https://download.qt.io/archive/qt/

#### 其他第三方库
* [EventBus](https://github.com/greenrobot/EventBus) <br/>主要用于插件间数据传输。项目中包含源码。
* [zlib](http://chaocc.wang/package/zlib1211.zip) <br/>
  主要用于压缩, 建议使用 1211 版本, 链接为下载地址。<br/> 
  [Windows版本](https://github.com/startalkIM/startalk_pc/tree/master/Depends/zlib)已经提供编译好的lib，其他平台需要自己编译。
* [openssl](http://chaocc.wang/package/openssl-1.1.1.tar.gz) <br/>
  建议使用 1.1.1 版本, 链接为下载地址。<br/>
  [Windows版本](https://github.com/startalkIM/startalk_pc/tree/master/Depends/openssl)已经提供编译好的dll, 其他平台需要自己编译。
* [libcurl](http://chaocc.wang/package/curl-7.61.0.zip) <br/>
  http组件, 链接为下载地址。<br/>
  [Windows版本](https://github.com/startalkIM/startalk_pc/tree/master/Depends/curl)已经提供编译好的dll, 其他平台需要自己编译。
* [protobuf](http://chaocc.wang/package/protobuf-2.6.1.zip) <br/>
  建议使用2.6.1版本。链接为下载地址。<br/> 
  [Windows版本](https://github.com/startalkIM/startalk_pc/tree/master/Depends/protobuf)已经提供编译好的dll, 其他平台需要自己编译。
* [qzxing](https://github.com/ftylitak/qzxing) <br/>
  主要用于二维码生成与识别。项目包含源码, 源码有部分修改。
* [quazip](https://github.com/stachenov/quazip) <br/>
  主要用于压缩、解压文件。项目包含源码, 源码有部分修改。
* [cJson](https://github.com/DaveGamble/cJSON) <br/>
  主要用于json处理, 项目包含源码。
* [breakpad](https://github.com/google/breakpad) <br/>
  主要用于崩溃反馈与分析, 项目包含源码, 源码有部分修改。

#### 核心库
[LogicBase](https://github.com/startalkIM/startalk_pc/tree/master/Depends//LogicBase) 为核心库, 源码暂不开放, 使用时需要手动依赖并拷贝到运行目录。

***

## Windows

### 软件安装
### 编译
### 开发环境搭建

***

## Linux
### 软件安装
### 编译
### 开发环境搭建

***

## MacOs
### 软件安装
### 编译
### 开发环境搭建
