### enzyme and jest：
### 配置文件：
* babel.config.js
* jest.config.js  参考文档：https://jestjs.io/docs/zh-Hans/getting-started
执行yarn --init
1、自动生成jest.config.js
2、自动在package.json文件加入以下（若自己没有配置的话，才会询问这个选项）
```
"scripts": {
  "test": "jest"
}
```
然后可以直接使用npm run test或者yarn test

更新快照： jest --updateSnapshot更新快照

jsdom需配置 testEnvironment: "jest-environment-jsdom-global"
jsdom: a headless browser implemented completely in JS

* package.json
* tsconfig.json


### 需要装的依赖包：(安装需要的包的时候最好去搜索一下外层有没有，通过lerna管理的)
```
"devDependencies": {
  // react组件需要
  "@types/react": "^16.7.3",
  "@types/react-dom": "^16.0.9",
  // jest
  "jest": "^24.8.0",
  // enzyme
  "enzyme": "^3.10.0",
  "@types/enzyme": "^3.10.3",
  "enzyme-adapter-react-16": "^1.14.0",
  // css需要
  "identity-obj-proxy": "^3.0.0",
  // 转换ts
  "ts-jest": "^24.0.2",
  // 转换es
  "babel-jest": "^24.8.0",
  // babel.config.js配置需要
  "@babel/core": "7.0.0",
  "@babel/preset-env": "7.1.0",
  "@babel/preset-react": "^7.0.0",
  "@babel/preset-typescript": "^7.1.0",
  // jsdom
  "jest-environment-jsdom": "^24.8.0",
  "jest-environment-jsdom-global": "^1.2.0",
}
```
2019.11.15