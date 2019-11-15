## Jest有生成单元测试报告的功能，通过报告我们可以查看测试用例的语句覆盖率，分支覆盖率，函数覆盖率和行覆盖率等等。
- 参考文档： https://medium.com/@krishankantsinghal/how-to-read-test-coverage-report-generated-using-jest-c2d1cb70da8b
以art-core的packages/art-lib-utils/src/utils/classnames.ts为例，对其编写测试用例packages/art-lib-utils/__test__/classnames.test.ts
```
// classnames.test.ts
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
classnames.ts
```
const hasOwn = {}.hasOwnProperty;

export function classNames(...args: any[]): string {
  const classes: any[] = [];

  for (let i = 0; i < args.length; i++) {
    const arg = args[i];
    if (!arg) { continue; }

    const argType = typeof arg;

    if (argType === 'string' || argType === 'number') {
      classes.push(arg);
    } else if (Array.isArray(arg) && arg.length) {
      const inner = classNames.apply(null, arg);
      if (inner) {
        classes.push(inner);
      }
    } else if (argType === 'object') {
      for (const key in arg) {
        if (hasOwn.call(arg, key) && arg[key]) {
          classes.push(key);
        }
      }
    }
  }

  return classes.join(' ');
}
```
## 1、生成测试报告
可执行
```
jest --coverage
```
或者通过jest的配置文件，把collectCoverage设置为true
```
// jest.config.js
// Indicates whether the coverage information should be collected while executing the test
collectCoverage: true,
```
然后执行
```
jest
```
可以看到控制台打印出了测试覆盖率的表格，art-lib-utils下面多了coverage的文件夹
![测试报告表格](./assets/9255fd25-432f-44fb-bd4c-7fffadc83092.png)
![测试报告表格](./assets/d23d9a1d-c2a9-4ce3-a9b3-8c478da9c2ee.png)
## 2、测试报告分析
### （1）控制台的测试覆盖率表格（当前只写了classnames一个测试用例文件）
![测试报告表格](./assets/WX20191115-162729.png)
### （2）新增的测试报告文件夹
![测试报告表格](./assets/d23d9a1d-c2a9-4ce3-a9b3-8c478da9c2ee.png)
### （3）在浏览器打开index.html文件可以看到报告：
![测试报告表格](./assets/5e2dc9b5-ba39-43f9-91c2-da6c07c04a34.png)
### （4）表头
- File：文件数，当前一共运行了一个测试用例；
- Statements：语句，当前的语句覆盖率是100%；
- Branches：分支，当前的分支覆盖率是94.44%；
- Functions：函数，当前的函数覆盖率是100%；
- Lines：行，当前的行覆盖率是100%；
- Uncovered Line：标出了源码中未覆盖到的行数，从（1）表格的最后一列可以看到是源文件classnames.ts的第16行 if (inner)这里没有覆盖到。
- File列后面的状态条颜色：粉色标识statements没有被覆盖完；桔色标识functions没有覆盖完；黄色标识分支没有被覆盖完。
### （5）点击进入每个源文件查看测试覆盖的详情
![测试报告表格](./assets/0a214bd5-9652-48df-a05e-a17d8d248edd.png)
![测试报告表格](./assets/4febb356-25e8-4de9-9c5b-7fc44b0defc9.png)
每行代码前可能有不同的标记：
E：代表if...else...语句的else路径没有被覆盖到。
I：代表if...else...语句的if路径没有被覆盖到。
Nx：代表这行代码被执行的次数。
红色高亮：未被执行的语句或代码段。

- 被标了E的16行，提示我们这里的else路径没有被执行，也就是说没有测试到inner不为true的场景。所以我们添加了此场景
```
test('deep falsy or empty params and will return empty string', () => {
    expect(classNames([0], [{}], [''])).toBe('');
});
```
再次运行测试用例，发现测试branches的覆盖率已经为100%啦，表格最后一列的Uncovered Line也没有标出的行号了。
![测试报告表格](./assets/805b405b-3a86-4526-8bac-b578b0065217.png)
浏览器再次查看测试报告，也已经都是100%，且源码的166行前没有被标E啦。
![测试报告表格](./assets/956e42f9-ec48-4eaf-82be-cde283ec4d5d.png)
![测试报告表格](./assets/4f6ec5d3-ebb2-4cc1-977b-417d9a8d4c56.png)