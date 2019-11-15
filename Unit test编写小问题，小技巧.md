## 1、使用jest-each编写简单的参数化测试，减少重复的test代码
```
import { isEmpty } from '../src/utils/isEmpty';
import each from 'jest-each';

describe('Checks whether a value is empty', () => {
  each(['', 0, -0, false, null, undefined, [], {}]).test('%p is empty value and the function will return true', (value) => {
    expect(isEmpty(value)).toBeTruthy();
  });

  each(['1', 1, -1, true, [1, 2], {age: 18}]).test('%p is not empty value and the function will return false', (value) => {
    expect(isEmpty(value)).toBeFalsy();
  });
});
```
结果如下：
![测试报告表格](./assets/65bbdc11-a51d-4f15-83ad-804134e3f58c.png)