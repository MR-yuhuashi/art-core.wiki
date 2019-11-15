给art-core的packages/art-lib-utils编写测试用例，可参考 https://github.com/JedWatson/classnames
1、全局安装jest，若已安装，就不用这步骤了
```
yarn global add jest
```
2、在packages/art-lib-utils下的package.json添加一下依赖（需与art-core已有包的版本保持一致）
```
// package.json 
"devDependencies": {
  "@types/jest": "^24.0.12",
  "jest": "^24.8.0",
  "jest-environment-jsdom": "^24.8.0",
  "jest-environment-jsdom-global": "^1.2.0",
  "ts-jest": "^24.0.2"
}
```
3、通过jest --init配置jest.config.js
```
jest --init
```
可以看到工程下生成了新文件packages/art-lib-utils/jest.config.js，按照下面配置修改jest.config.js文件
```
// jest.config.js
// A set of global variables that need to be available in all test environments
  globals: {
    'ts-jest': {
      diagnostics: false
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

// A preset that is used as a base for Jest's configuration
  preset: 'ts-jest',

// The test environment that will be used for testing
  testEnvironment: 'jest-environment-jsdom-global',

// The regexp pattern or array of patterns that Jest uses to detect test files
  testRegex: "(/__tests__/.*|\\.(test|spec))\\.(ts|tsx|js)$",

// A map from regular expressions to paths to transformers
  transform: {
    '\\.(ts|tsx|js)$': 'ts-jest'
  },

// An array of regexp pattern strings that are matched against all source file paths, matched files will skip transformation
  transformIgnorePatterns: [
    "/node_modules/"
  ]
```
4、在packages/art-lib-utils下创建__test__文件夹，对src下面的文件写出的用例都放在__test__文件夹下。如对src/utils/classnames.ts写测试用例，可创建文件__test__/classnames.test.ts。目录结构如下：
![测试报告表格](./assets/5533a092-95dc-4a93-92cb-b1c5b7d1197d.png)
```
// __test__/classnames.test.ts

import { classNames } from '../src/utils/classnames';
import { isString } from 'util';

/**
 * 返回一个string
 * 入参的个数和类型：基本类型和引用类型
 */

describe('classnames', () => {
  test('pass some valid params and the result will be a string', () => {
    const result = classNames('active', 'btn', 2, '');
    expect(isString(result)).toBeTruthy();
  });

  test('pass valid params and result will be joined with empty space', () => {
    expect(classNames('active', 'btn', '')).toBe('active btn');
  });

  test('boolean params true and false both will be skipped', () => {
    expect(classNames(true, false, 'active')).toBe('active');
  });

  test('string params empty string will be skipped', () => {
    expect(classNames('', 'active', 'btn')).toBe('active btn');
  });

  test('number params 0 will be skipped', () => {
    expect(classNames(+0, -0, 1, -1, 'active', 'btn')).toBe('1 -1 active btn');
  });

  test('undefined and null will be skipped', () => {
    expect(classNames(undefined, null, 'active', 'btn')).toBe('active btn');
  });

  test('array params will be joined', () => {
    expect(classNames(['active', 'btn1'], 'btn2', ['btn3', 'btn4'])).toBe('active btn1 btn2 btn3 btn4');
  });

  test('deep array params will also be joined', () => {
    expect(classNames(['active', ['btn1', 'btn2', ['btn3', 'btn4']]], 'btn5')).toBe('active btn1 btn2 btn3 btn4 btn5');
  });

  test('object params will join the truthy key', () => {
    expect(classNames({active: 1, btn1: true, btn2: '1', btn3: undefined}, 'btn4')).toBe('active btn1 btn2 btn4');
  });

  test('not support deep object params and will skip the children key', () => {
    expect(classNames({active: 1, btn1: true, btn2: '1', btn3: { a: 1, b: 0 }}, 'btn4')).toBe('active btn1 btn2 btn3 btn4');
  });

  test('support any type params and will join together', () => {
    expect(classNames(
      { active: 1, btn1: true, btn2: '1', btn3: { a: 1, b: 0 } },
      'btn4',
      [undefined, [1, 2], ['a', 'b']],
      0))
    .toBe('active btn1 btn2 btn3 btn4 1 2 a b');
  });
});
```
5、在packages/art-lib-utils下只执行这一个测试用例
```
jest ./__test__/classnames.test.ts
```
可看到测试用例全部通过
![测试报告表格](./assets/82ec9d72-a065-4e7f-ba2d-d37ff2e1d858.png)
```
或者执行
```
npm run test
```
或者
```
yarn test
``
Ps：必须在package.json里面配置
```
"scripts": {
  "test": "jest"
},
```
才可以执行npm run test或者yarn test来运行所有的测试用例。