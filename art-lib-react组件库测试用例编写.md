此文档简要介绍如何给art-core工程添加单元测试。以给packages/art-lib-react包添加为例。
主要工具：
- jest：参考文档 https://jestjs.io/docs/en/getting-started
- enzyme：参考文档 https://airbnb.io/enzyme/
## 一、安装相关依赖包，添加相关配置
1、在art-core工程下的packages/art-lib-react文件夹下安装jest。
```
yarn add --dev jest @types/jest
```

jest需要全局安装，若没有，需安装
```
yarn global add jest
```

2、初始化jest.config.js
```
jest --init
```

此命令会先询问一些jest的基本配置，可按下图回答，会自动添加packages/art-lib-react/jest.config.js。
![测试报告表格](./assets/23da39f2-61cb-41de-b262-5a186c30baa7.png)

3、安装babel核心库，处理es6， react，和typescript
```
yarn add --dev babel-jest @babel/core @babel/preset-env @babel/preset-react @babel/preset-typescript
```

4、art-lib-react/babel.config.js文件配置
```
module.exports = {
  presets: [
    [
      '@babel/preset-env',
      {
        targets: {
          node: 'current'
        }
      }
    ],
    '@babel/preset-typescript',
    '@babel/preset-react'
  ]
}
```

5、为了更好地支持类型检查，需安装ts-jest https://github.com/kulshekhar/ts-jest
```
yarn add --dev ts-jest
```

6、为了支持css，scss，需安装identity-obj-proxy
```
yarn add --dev identity-obj-proxy
```

7、模拟jsdom，需安装jest-environment-jsdom 和 jest-environment-jsdom-global
```
yarn add --dev jest-environment-jsdom jest-environment-jsdom-global
```

8、安装enzyme相关包。需要根据react的版本安装相对应的适配器，这里安装enzyme-adapter-react-16，稍后还需要进行配置。
```
yarn add --dev enzyme enzyme-adapter-react-16 @types/enzyme @types/enzyme-adapter-react-16
```

9、转换 Enzyme包装类型匹配 Jest 的快照，需安装 enzyme-to-json
```
yarn add --dev enzyme-to-json
```

10、可按如下配置修改jest.config.js文件
```
// jest.config.js

// A set of global variables that need to be available in all test environments
globals: {
    'ts-jest': {
      diagnostics: false,
      babelConfig: true
    }
},

// An array of file extensions your modules use
moduleFileExtensions: [
    "js",
    "json",
    "jsx",
    "ts",
    "tsx",
    "node"
],

// A map from regular expressions to module names that allow to stub out resources with a single module
moduleNameMapper: {
    "\\.(css|less)$": "identity-obj-proxy"
},

// A preset that is used as a base for Jest's configuration
preset: 'ts-jest',

// A list of paths to modules that run some code to configure or set up the testing framework before each test
setupFilesAfterEnv: ["./__test__/setupTests.js"],

// A list of paths to snapshot serializer modules Jest should use for snapshot testing
snapshotSerializers: ["enzyme-to-json/serializer"],

// The test environment that will be used for testing
testEnvironment: "jest-environment-jsdom-global",

// The regexp pattern or array of patterns that Jest uses to detect test files
testRegex: '(/__tests__/.*|\\.(test|spec))\\.(ts|tsx|js)$',

// A map from regular expressions to paths to transformers
transform: {
    "^.+\\.(js|jsx)$": "babel-jest",
    "^.+\\.(ts|tsx)$": "ts-jest"
},
```

## 二、测试用例概览
1、在art-lib-react下创建__test__文件夹，存放测试用例文件。首先在art-lib-react下创建setupTests.js文件，配置enzyme-adapter-react-16，这样就不需要在每个test文件都配置一遍。
```
// art-lib-react/setupTests.js
import { configure } from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';

configure({ adapter: new Adapter() });
```

2、编写测试用例，如给键盘组件写: art-lib-react/__test__/keyboard/key.test.tsx
```
import React from 'react';
import { shallow } from 'enzyme';
import toJson from 'enzyme-to-json';
import { Key } from '../../src/components/keyboard/Key';

/**
 * 标签正确 i
 * props传值text onPress
 * 绑定的events
 * 绑定的class name
 */
const testOnPress = jest.fn((msg) => {return msg; });
const keyText = 'my key';

const wrapper = shallow(<Key text={keyText} onPress={testOnPress} />);

test('create correct snapShot', () => {
  expect(toJson(wrapper)).toMatchSnapshot();
});

/**
 * 标签正确，为 i 标签
 */
describe('have correct tag and content', () => {
  test('have one tag of i and text from props', () => {
    expect(wrapper.find('i').length).toBe(1);
    expect(wrapper.find('div').length).toBe(0);
    expect(wrapper.text()).toBe(keyText);
  });
});
```

3、在art-lib-react下执行用例：
```
jest __test__/keyboard/key.test.tsx
```

结果如下，可看到所有的测试用例通过：
![测试报告表格](./assets/9b0873f0-bde5-471c-8ad5-a2bc46fcd8bc.png)

如果遇到下面的错误，可以这样解决：在tsconfig.json中添加
```
// tsconfig.json
"compilerOptions": {
    "preserveSymlinks": true
}
```

![测试报告表格](./assets/728b0edf-4dea-401c-a74c-a13394c75c82.png)


