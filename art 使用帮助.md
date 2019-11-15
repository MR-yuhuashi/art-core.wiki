支持环境：
目前支持mac安装使用，window暂未验证。
# 简介
## 一、 art是什么
art 是一款前端工程化开发框架，扩展支持目前主流的前端技术框架（angular.js，vue.js, react.js）。目前主要支持react开发。

目前art可支持：
1.  常规的SPA单页面应用（react）开发
2.  支持微信小程序开发
3.  支持SSR服务器端渲染开发 

## 二、art的开发背景
art的产生源自于日常需求，art最初负责用指令的方式自动初始化项目。

art在最初设计的时候是设计成多模块应用，同时也支持单页面应用，之所以设计成多模块应用，考虑业务分类的颗粒度越细，一方面便于代码管理，另一方面对某个模块的错误可控，不影响其他模块。

随着项目经验的累积，继而在之前的基础上支持了工程化工具升级，向前兼容，另外在公共交互组件库上也做了一套封装优化，使交互效果更流畅等一系列工作。

基于art在钱牛牛业务组中使用一年多，沉淀了很多组件，可以高效的完成新业务的开发工作。

art截止到目前，对于开发人员的学习成本较低，开发人员只需要关注业务本身，如对react.js语言熟悉可无缝对接。

也考虑到非前端的学习成本，art对代码分类清晰，降低开发门槛。钱牛牛目前有两位非程序员同学（一位零基础，一位有一点点前端vue开发经验。）通过art独立开发过多个需求。
## 三、art有哪些优点
1.  art可以用指令化的方式构建项目、项目中的模块等。
2. 开发业务方面也集成了多个实用工具: 自动生成interface文件及mock数据。开发者在后端开发不修改接口的规范前提条件下，只需要负责业务开发及mock接口调通即可，后续前后端联调可无缝对接。
3. art中集成了自己开发的基础UI组件。尤其是在移动端，交互方式比之前传统模式更接近原生效果。
4. 在开发完成业务后，通过指令编译测试包或生产包，并物理隔离存放，避免编译错误导致结果污染。
5. 最后，还留有参数配置，可在测试环境中调用生产接口，亦可在生产环境访问测试接口。更好的提供在线调试功能。
6. 即便是第三方的代码，也都经过优化去除冗余，移植到我们自己的项目库中提供组件服务，art的主要目的是帮助开发者做脏累活及重复劳动。让开发者专注于业务本身。

## 四、文档编辑参与名单 
1.  @黄慧 参与art构建SSR项目的文档编辑工作。
2.  @张香玉 在编辑文档的过程中把art的指令操作升级更自动化。
3.  @喻国民 参与art构建微信小程序的文档编辑工作。
4.  @张强 参与art构建SPA的文档编辑工作。
5.  @钟博文 的art业务设计。

# 全局安装art
art需要全局安装，指令可全局调用。
## 一、准备工作
1. node.js 10.13.0以上的版本：https://nodejs.org/en/download/。
2. 安装yarn或者npm（推荐安装yarn）。
yarn yarn下载地址：https://yarnpkg.com/en/docs/install#mac-stable
npm npm下载地址：https://www.npmjs.com/get-npm

## 二、全局安装art-cli-tool
```
yarn global add art-cli-tool
```

Or:
```
npm install art-cli-tool -g
```

安装完成之后再查看art版本，确认是否安装成功
```
art -v
0.0.41
```

## 三、配置开发环境host
这样，art全局安装就成功了。本地开发的时候需要做个host映射。内容如下
```
127.0.0.1    me.dev.com
```

# art的指令介绍
## 一、art提供哪些指令

执行art指令后，我们可以看到art提供的指令方式:
```
$ art
Usage: art <command> [options]

Commands:
  art build    build an art project with release mode 
  art create   create art scaffold react,miniprogram 
  art dll      using DllPlugin an venus project with optimized mode 
  art publish  publish compiled art modules 
  art remove   remove one or more modules
  art serve    Serve one or more modules
  art tools    choose any art tool you would like to use 
  art update   Check project art dependencies updates, conforming to Semantic
               Versioning
```

在终端执行指令的时候，目前的开发方式很友好，会渐进式提示。

```
$ art build

build an art project with release mode 

Options:
  -m, --modules  you should project modules                           [required]
  -v, --version  Show version number                                   [boolean]
  -h, --help     Show help                                             [boolean]

Examples:
  art build -m="a,b,c"  build production version with given modules

Missing required argument: m
```

## 二、指令分解介绍
下面简单的介绍几个常用的指令，如果尝试，建议在新文件夹中尝试，避免生成冗余文件在系统文件夹中：
```
art create      // 创建项目或创建项目的模块。
```

```
art dll         // 公共模块分离。
```

```
art serve       // 启动项目对应的模块，可以同时启动多个模块
```

```
art tools       // 使用art内部的开发小工具，目前有markdown解析成interface和mock api功能
```

```
art build       // 编译成测试或生产包
```

```
art publish     // 推送到指定的服务器，需要在服务器端配置推送接受服务才能启用
```

```
art remove      // 删除某个或者多个模块
```

```
art update      // art版本升级
```
具体用法参见后续构建项目中的用法。

# 使用art构建SPA项目
## 一、如何构建SPA单页面应用
### 1. 创建项目文件夹
```
$ mkdir art-demo && cd art-demo
```

### 2. 在新建项目文件夹中执行art指令构建项目
```
$ art create project -s="react"
$ project name: art-demo                  // 设置项目名，创建项目完成之后，会在根目录的package.json中设置成项目名称。
$ project desc: create art-demo project   // 设置项目概述
$ project virtual path: client            // 在指令构建完毕之后，项目根目录下创建指定path的文件夹，相关的开发环境代码都归类在这个文件夹中
$ module name: home                       // 创建项目的第一个模块名
$ scaffoldType                            // 目前唯一选项为react
? What scaffold do you want to choice? (Use arrow keys)
❯ react/h5
? Install dependencies now? (Y/n)Y
? Please choose one package manager (Use arrow keys)
❯ yarn
  npm
? Start serving modules? (Y/n)Y
? Please confirm above modules you could like? (Y/n)Y
```

根据客户端安装环境的差异，如果安装依赖包失败的情况下，可以用yarn或npm重新执行安装指令。最后生成目录结构如下：
```
.
├── README.md
├── art.config.js
├── client
│   ├── common
│   │   └── services
│   │       └── WebApiCommon.ts
│   └── home
│       ├── index.tsx
│       ├── routes.tsx
│       ├── services
│       │   ├── IndexService.ts
│       │   └── interfaces
│       │       └── IIndexService.ts
│       ├── styles
│       │   ├── index.less
│       │   └── index.tsx
│       └── views
│           └── Index.tsx
├── mock
│   └── home
│       └── IndexController.ts
├── package.json
├── tsconfig-mock.json
├── tsconfig.json
├── tslint.json
└── yarn.lock
```
### 3. 启动项目的模块
运行完毕后，访问local对应的路径即可访问。需要先配置本地hosts（详见全局安装art中的配置开发环境host）
```
$ art serve -m='home'
[nodemon] 1.19.1
[nodemon] to restart at any time, enter `rs`
[nodemon] watching: /Users/zing/person/demo/mock/**/*
[nodemon] starting `node /Users/zing/person/demo/node_modules/art-server-mock/dist/index.js --ART_MODULES "[\"home\"]" --ART_WEBPACK_PORT 3003`
You can now view demo in the browser.

  Local:            http://localhost:3004/
  On Your Network:  http://10.8.30.147:3004/

To create a production build, use art build.

No type errors found
No lint errors found
Version: typescript 3.5.3, tslint 5.18.0
Time: 6638ms
[15:27:28] Found 0 errors. Watching for file changes.
```

访问效果如下：
![测试报告表格](./assets/3b06eaa4-737b-4a0f-b731-019d8ba52b48.png)
进入第一个模块后，有个初始化的默认模板效果，路径上的home就是刚刚创建的第一个模块：
![测试报告表格](./assets/76a439c9-0960-4328-b37a-5c978516e01f.png)

### 4. 如何新增模块
后续同个项目中增加模块，只需要执行art create就可以新增模块，然后把之前的art serve指令终端，参数中把新增的模块添加进去，就可以同时启动一个项目的多个模块。
```
$ art create module -s='react'
? module name: demo
scaffoldType: react
? What scaffold do you want to choice? react/h5
// 先关闭原来的art serve指令
$ art serve -m='home demo'
```


### 5. 编译模块
```
$ art build -m="home"
? please chioce one environment to build Integrate Testing
current build environment is: Integrate Testing
moduleName:  home
{
  client/home: ["polyfills", "./client/home/index.tsx"]
}
? Please confirm above modules you could like? Y
```

- 
- 这里选择的是编译成测试环境模块（可以在选择编译类型的时候切换成生产环境的模块），可以看到目录结构发生变化，根目录下生成了debug及public文件夹。二公共模块就分离到对应的文件夹下，编译项目的时候需要这些公共模块，结构如下：
```
.
├── README.md
├── art.config.js
├── client
│   ├── common
│   │   └── services
│   │       └── WebApiCommon.ts
│   └── home
│       ├── index.tsx
│       ├── routes.tsx
│       ├── services
│       │   ├── IndexService.ts
│       │   └── interfaces
│       │       └── IIndexService.ts
│       ├── styles
│       │   ├── index.less
│       │   └── index.tsx
│       └── views
│           └── Index.tsx
├── debug
│   └── client
│       └── vendors
│           └── 20190522_v1
│               ├── art_framework.20190522_v1.js
│               └── manifest.json
│       └── home
├── mock
│   └── home
│       └── IndexController.ts
├── package.json
├── public
│   └── client
│       └── vendors
│           └── 20190522_v1
│               ├── art_framework.20190522_v1.js
│               └── manifest.json
├── tsconfig-mock.json
├── tsconfig.json
├── tslint.json
├── yarn-error.log
└── yarn.lock
```

### 6. 生产环境启用静态资源cdn
- 上一章节讲如何编译模块，如果项目需要进入生产环境，可能有需要上架cdn的需求，这时候要对art的配置文件进行修改，支持生产环境启用静态资源cdn，修改配置参数见下代码注释
```
// ./art.config.js
const projectVirtualPath = 'client';

const artConfig = {

  projectVirtualPath,

  // The version
  version: Date.now(),

  // If true will received `public/some/module/bundle229503e9d2e481b9223c.js`
  // If false will received `public/some/module/bundle.js`
  enableBundleHashName: false,

  devHost: {
    dev: "http://me.dev.com",
    prod: "http://me.dev.com"
  },

  webpack: {
    entry: {
      [`${projectVirtualPath}/home`]: ["./client/home/index.tsx"]
    },
    output: {
      // Config CDN path for static files, images ....
      intePublicPath: 'replace_it',
      prodPublicPath: 'replace_it'  // 这里设置成静态资源cdn地址
    },
    dll: {
      version: 'dll_version_01',
      vendors: [] // modify this option cautiously
    }
  }
}

module.exports = artConfig;
```

## 二、自动生成interface及mock api
### 1. 开发interface和mock api这个功能的初衷
- 自动生成interface的意义是什么？
- art的react版本中，对后端给予的接口类型做了严格校验，如果类型不符合，将会在开发的过程中就报错提示，增加代码严谨性。


- 自动生成mock api的意义是什么？
- 之前：
- 当前研发主流前后端解耦开发。但即便是解耦，我们还能发现开发流程存在接口文档滞后前端需要等待过长。接口开发过程中修改，前端要去手动修改接口数据格式之后再去业务代码进行修改。
- 
- 之后：
- 可以通过art内部提供的art-tools指令，自动生成mock数据，减少前端录入mock数据的时间以及避免出错率。直接去业务代码进行修改或者在接口函数内做DTO数据格式化转换就可以了。
- 当然，能提高这个开发效率的时候，对接口文档也有一些格式化的要求。详看下个小段。

### 2.  生成interface和mock api之前需要什么
- 以home模块为例，在根目录下访问./client/home/services，在这个目录下创建个新的文件夹叫api-docs, 里面放入api的接口文档，如下：
```
.
├── README.md
├── art.config.js
├── client
│   ├── common
│   │   └── services
│   │       └── WebApiCommon.ts
│   └── home
│       ├── index.tsx
│       ├── routes.tsx
│       ├── services
│       │   ├── IndexService.ts
│       │   ├── api-docs
│       │   │   └── IIndexService.md
│       │   └── interfaces
│       │       └── IIndexService.ts
│       ├── styles
│       │   ├── index.less
│       │   └── index.tsx
│       └── views
│           └── Index.tsx
├── debug
│   └── client
│       └── vendors
│           └── 20190522_v1
│               ├── art_framework.20190522_v1.js
│               └── manifest.json
├── mock
│   └── home
│       └── IndexController.ts
├── package.json
├── public
│   └── client
│       └── vendors
│           └── 20190522_v1
│               ├── art_framework.20190522_v1.js
│               └── manifest.json
├── tsconfig-mock.json
├── tsconfig.json
├── tslint.json
├── yarn-error.log
└── yarn.lock
```

这里再api-docs文件夹中存放了IIndexService.md文档，内容如下：
```
## 首页信息获取接口

#### detail

| 类别 | 详情 |
| --- | --- |
| request-method | GET                            |
| request-url    | /v1/home/info             |


#### params

| 参数名    | 类型  | 说明     | 示例             | 值选项 | rename |
| -------- | ---- | ---     | ----             | ----- | ------ |


#### explain

| 参数名           | 类型      | 说明                 | parents | 示例  | 值选项 | rename |
| --------------- | --------- | ------------------- | ------- | ---- | ----- | ------ |
| title     | string     |   标题      | data    |      |        |       |

#### example

```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "title": "hello world"
    }
}
```
重要：目前的接口文档的markdown需要严格按照这样的格式书写，才能自动生成interface和mock api。

### 3.  markdown文件规范太复杂怎么办
- 上面的markdown要求很严格，因为解析markdown文档语法树以至于增加书写难度，我们正在开发markdown可视化编辑工具，等开发完毕后可以极大的降低书写难度。

### 4. 如何自动生成interface和mock api
- 命令行中输入art tools，可以看到目前支持的工具（目前仅有md to api），选择回车后如下:
```
$ art tools
? please choose one tool to execute (Use arrow keys)
❯ md to api

Will execute md to api
? Which module would you like to modify？
example: home mine 
input module name : home             // 输入home模块，对home模块的markdown进行解析
{
  client/home: ["./client/home/index.tsx"]
}
? Please confirm above modules you could like? Yes
Start markdown file to interface file compilation, please wait...
"[
  "client/home/services/api-docs/IIndexService.md"
]"
You have successfully compiled the above md files to interface file~~~


"[
  "client/home/services/api-docs"
]"
? We find these modules docs are first create. Do you need to create mock? Yes
Start markdown file to mock file compilation, please wait...
"[
  "client/home/services/api-docs/IIndexService.md"
]"
You have successfully compiled the above md files to mock file~~~
```

如果markdown格式不正确，请检查markdown文档。成功之后，会生成对应的文件如下：
```
.
├── README.md
├── art.config.js
├── client
│   ├── common
│   │   └── services
│   │       └── WebApiCommon.ts
│   └── home
│       ├── index.tsx
│       ├── routes.tsx
│       ├── services
│       │   ├── IndexService.ts
│       │   ├── api-docs
│       │   │   ├── IIndexService.md
│       │   │   └── doc-manifest.json   // 这个文件里面存放生成规则及hash，如希望重新生成mock数据，删除此文件再重新执行art tools流程。
│       │   └── interfaces
│       │       └── IIndexService.ts     // 生成的interface文件
│       ├── styles
│       │   ├── index.less
│       │   └── index.tsx
│       └── views
│           └── Index.tsx
├── debug
│   └── client
│       └── vendors
│           └── 20190522_v1
│               ├── art_framework.20190522_v1.js
│               └── manifest.json
├── mock
│   └── home
│       ├── IIndexServiceController.ts    // 生成的mock api接口
│       └── IndexController.ts
├── package.json
├── public
│   └── client
│       └── vendors
│           └── 20190522_v1
│               ├── art_framework.20190522_v1.js
│               └── manifest.json
├── tsconfig-mock.json
├── tsconfig.json
├── tslint.json
├── yarn-error.log
└── yarn.lock
```

直观对比：

![测试报告表格](./assets/916b4f86-ff90-428d-abed-6a8c82a87695.png)

### 5. 修改mock数据后如何重启服务
直接在启动模块服务的终端命令行里面输入rs后回车，会重启mock服务。在浏览器中刷新，就能看到更新后的mock结果。

## 三、如何在视图文件中使用接口函数
### 1. 编辑接口文件

```
// 打开文件路径为 client/home/services/IndexService.ts
import WebApiCommon from 'client/common/services/WebApiCommon';
import { IIIndexServiceService, AjaxResult, IV1HomeInfo } from './interfaces/IIndexService';

export default class IndexService extends WebApiCommon implements IIIndexServiceService {

  private v1HomeInfoDto(result): AjaxResult<IV1HomeInfo> {
    return result;
  }

  public v1HomeInfo(): Promise<AjaxResult<IV1HomeInfo>> {
    return this.requestGet('/v1/home/info', {
      transformResponse: this.v1HomeInfoDto
    });
  }
}
```
### 2. 编辑视图文件

```
// 打开文件路径为 client/home/views/Index.tsx
import React from 'react';
import IndexService from '../services/IndexService';
import CoreComponentAll from 'art-lib-react/src/core_all/CoreComponentAll';

export default class ViewIndex extends CoreComponentAll<any, any> {

  constructor(props, context) {
    super(props, context);
    this.indexService = new IndexService();
  }

  public indexService: IndexService;

  public state = {
    title: ''
  };

  public clickToRequest() {
    console.log('click to request');
    this.indexService.v1HomeInfo()
      .then((result) => {
        const res = result.data;
        this.setState({
          title: res.title
        });
      })
      .catch((err) => {
        console.log('haha, it\'s error here');
      });
  }

  public render() {
    const { title } = this.state;
    return (
      <div className="index-page">
        <div className="title">{title ? title : `welcome to art`}</div>
        <button className="btn-request" onClick={this.clickToRequest.bind(this)}>Click to Request</button>
      </div>
    );
  }
}
```
访问页面，点击页面按钮后，可以看到按钮上的文字从“welcome to art”变成“hello world”.

### 3. 联调阶段的接口设置
- 启动home模块状态下，编辑domains设置接口源
```
// 打开文件路径 client/common/services/WebApiCommon.ts
import WebApiH5 from 'art-lib-common/src/core-h5/WebApiH5';
import { AxiosResponse } from 'axios';

declare global {
  interface Window { GLOBAL: any; }
}
const GLOBAL = window.GLOBAL || {};

const domains = {
  me: GLOBAL.routeUrl,
  inte: 'https://inte.example.com'    // 这里修改成联调的测试接口
  prod: 'https://prod.example.com'    // 这里修改为生产环境接口地址
};

export default class WebApiCommon extends WebApiH5 {
  constructor() {
    super(domains);
    this.setBasicRequestConfig({
      headers: this.config.headers
    });
  }

  private config = {
    headers: {
      'X-Token': 'YourCustomizedHeader'
    }
  };

  protected responseInterceptor(response: AxiosResponse): any {
    return JSON.parse(response.data);
  }
}
```
### 4. 切换访问接口源
- http://me.dev.com:3004/home?env=me#/
- 该地址中参数env为接口源参数，domains中设置的接口源为参数值，即可切换。
- 例如： http://me.dev.com:3004/home?env=inte#/
-             http://me.dev.com:3004/home?env=prod#/
- 备注： 访问编译生产环境代码包，默认不需要env参数，访问即是生产环境接口源。
              同样，生产环境代码通过携带env参数，也可以访问测试环境接口源，支持在线调试。

### 小结语
上述流程操作，即可完成一个spa的模块开发。

# 使用art构建微信小程序项目
## 一、art开发微信小程序的优点
- 可以在编写代码时脱离官方ide
- 可以方便快捷的管理第三方依赖包
- 自带mock快速对接api
- 同样支持TypeScript开发
- 支持less编写css
- 对接art的图片压缩等编译时功能

## 二、创建一个小程序项目
创建一个文件夹用于存放小程序项目代码。
```
$ mkdir art-wx && cd art-wx
```

创建一个小程序项目。
```
$ art create project -s="miniprogram"
? project name:  # 写入项目名，默认文件夹名
? project desc:  # 项目描述，默认空
? project virtual path: art/test  # 项目虚拟路径配置 建议保证与其他项目保持不同，默认空
? module name: home # 默认不创建
```

完成项目基础文件创建。

如果使用默认的提示快捷 安装依赖包 及 启动本地服务 成功则可直接跳转至第四步。

安装依赖包
```
$ yarn install
$ yarn add art-lib-common-miniprogram art-lib-utils art-lib-utils-wx art-server-mock-miniprogram art-webpack-miniprogram // art依赖包安装
```

最终生成一个项目的基本目录:
```
.
├── ./client # 项目开发文件夹，相当于小程序的app
│   ├── ./client/app.json # 小程序公共配置
│   ├── ./client/app.ts # 小程序逻辑问及
│   └── ./client/common # 小程序公共内容文件夹
│        └── ./client/common/services # 小程序服务公共代码
│             └── ./client/common/services/WebApiCommon.ts # 小程序api基础类
├── ./debug # 开发代码打包后的代码，可用于测试和生产 于art-serve后创建
├── ./mock # mock数据文件夹
├── ./package.json # 关于项目的第三方包相关配置信息
├── ./art.config.js # art项目的配置文件
├── ./tsconfig-mock.json # mock的ts配置
├── ./tsconfig.json # ts配置文件
├── ./tslint.json # ts-lint配置文件
├── ./typings # 关于微信api的类型文件
├── ./README.md
└── ./node_modules # 第三方依赖包文件夹
```

## 三、如何创建微信中的一个page
小程序在开发的时候没有模块的概念。包含一个描述整体程序的 app 和多个描述各自页面的 page。
每个page的开发还是和小程序相同，client文件夹相当于小程序的app，创建的页面会生成在client文件夹下。
```
$ art create module -s="miniprogram"
? module name: mine # 填入生成的模块路径
```

完成新模块创建, 本地开发启动热更新服务
```
$ art serve
```

命令完成进程不断会实时将client下的内容更新到debug目录下，用于微信开发者工具查看。
打开微信开发者工具

## 四、如何在微信开发者工具中同步调试
打开微信开发这工具，点击下载
登陆微信，选择小程序，点击添加一个小程序
![测试报告表格](./assets/fde962f3-8c45-492a-8b17-97b7fb8b1327.png)

我们项目本身已经构建好了，只需要导入，选择导入项目
项目名称：art-wx   根据自己情况任意设置
目录:  把路径选择至创建项目路径的debug文件夹中虚拟路径文件夹下，保证 app.js等相关配置文件在打开项目的第一级。 如/Users/ygm/Documents/demo/art-wx/debug/art/test
AppID: 这里使用测试号即可
![测试报告表格](./assets/c56e51fb-c12e-4083-a8b5-22a6e1946299.png)

点击导入，会打开默认的第一个页面
![测试报告表格](./assets/fe3297e8-e5df-4a73-af47-88f88049df3d.png)

在art serve的时候mock服务也已经启动，但是需要把小程序开发也配置在对应的环境
点击开发工具工具栏的普通编译，添加编译模式
模式名称: home-index 根据当前页面自己定义
启动页面: home/pages/index 默认的是当前启动的页面，替换则打开其他页面
启动参数: env=local 对应在service中配对的环境参数 默认local为本地mock的环境
![测试报告表格](./assets/cedd72b3-c1ed-4412-866d-f3602375e19f.png)

回到启动小程序的命令行终端界面，在启动命令进程界面中输入 rs 重启下mock编译，确保mock生成dist文件。
最后在开发者工具界面中点击确认，再点击页面中的按钮即可成功发起请求。

后面的开发只要在项目中编辑好代码，就会热更新至小程序开发工具中，进行同步连调。
更换模块即修改编译模式的启动页面即可。
## 五、小程序发布
在小程序开发工具中，对打开的对应小程序，点击工具栏中的上传代码，按照微信小程序官方流程即可发布，debug目录下的代码实际上已经是最终生产的小程序代码。

# 使用art构建SSR项目

## 一、如何构建SSR单页面应用
### 1.检查art-cli-tool版本
0.0.45版本开始支持SSR项目，如果版本过低，则升级至0.0.45（以下两种方式）
```
~ art -v
0.0.45
yarn global add art-cli-tool
npm install art-cli-tool -g
```

### 2.创建项目文件夹
```
mkdir ssr-project                                // 文件夹名称为ssr-project
cd ssr-project                                   // 进入该文件夹
```

### 3.在项目文件夹中创建项目
```
art create project -s="ssr-react"               // 项目名为ssr-react 
? project name: ssr-react                       // 设置项目名 
? project desc: ssr-project                     // 设置项目描述
? project virtual path: mkt/h5                  
? module name: home                             // 创建项目的第一个模块
scaffoldType: ssr-react
? What scaffold do you want to choice? 
> ssr/react                                     
create scaffold [ssr-react] project starting...
```

### 4.安装依赖
```
Creating scaffold [ssr-react] project succeed, the next step is installing dependencies!
? Install dependencies now? Yes                 // 安装依赖
? Please choose one package manager (Use arrow keys)
❯ yarn                                          // 通过yarn安装
  npm
```

安装成功后如下，按照提示进行操作
```
Install default dependencies successfully
serve your ssr application, please follow this:
run NODE_ENV=dev DEV_PORT=3001 art serve -m [module_replace] in web-react folder
run tsc -w, and then run node dist/server.js in  service-render folder
run tsc -w, and then run node dist/index.js in  service-web folder
```

在web-react文件下执行NODE_ENV=dev DEV_PORT=3001 art serve -m home
```
➜  web-react NODE_ENV=dev DEV_PORT=3001 art serve -m home
```

在service-render文件下先执行tsc -w
```
➜  service-render tsc -w
[11:33:00 PM] Starting compilation in watch mode...
[11:33:02 PM] Found 0 errors. Watching for file changes.
```

在service-render文件下再执行node dist/server.js
```
➜  service-render node dist/server.js
```

在service-web文件下先执行tsc -w
```
➜  service-web tsc -w
[11:34:52 PM] Starting compilation in watch mode...
[11:34:55 PM] Found 0 errors. Watching for file changes.
```

在service-web文件下再执行node dist/server.js
```
service-web node dist/index.js
Server is running at:  me.dev.com:13333
```

直接访问me.dev.com:13333/home，查看效果


如果由于网络等原因导致依赖安装失败，请手动进行安装


