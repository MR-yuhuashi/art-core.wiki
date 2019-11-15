
```
import React from 'react';
import sinon from 'sinon';
import { configure, shallow } from 'enzyme';
import Adapter from 'enzyme-adapter-react-16';

configure({ adapter: new Adapter() });

// 实际使用时，通常通过import导入
const module = {
  callApi: () => {
    return new Promise((resolve) => {
      setTimeout(() => {
        resolve({
          code: 0,
          message: '',
          data: {}
        })
      }, 500);
    });
  },
  createElement: () => {
    return (
      <div className="wrapper">
        <span className="name">John</span>
        <span className="age">20</span>
      </div>
    );
  }
}

// 一个test suite对应一个函数的测试
describe(`testing the function of ${module.callApi.name}`, () => {
  let stub: sinon.SinonStub;

  beforeEach(() => {
    // 使用 stub 替换原 module.callApi 函数
    // Note: stub === module.callApi
    stub = sinon.stub(module, 'callApi');
  });

  afterEach(() => {
    // Restore the default sandbox
    sinon.restore();
  });

  it('should receive a object has properties of contains code, message and data when called success', () => {
    stub.resolves({
      code: 0,
      message: '',
      data: {}
    });

    const received = module.callApi();
    const expected = {
      code: expect.any(Number),
      message: '',
      data: expect.objectContaining({})
    };

    expect(received).resolves.toEqual(expected);
  });

  it('should throw an error when called fail', () => {
    stub.rejects();

    const received = module.callApi();

    expect(received).rejects.toThrow();
  });
});

// test suite
describe(`testing the function of ${module.createElement.name}`, () => {
  let spy: sinon.SinonSpy;

  beforeEach(() => {
    // Note: spy === module.createSvg
    spy = sinon.spy(module, 'createElement');
  });

  afterEach(() => {
    // Restore the default sandbox
    sinon.restore();
  });

  it('should return a svg element when called', () => {
    const received = module.createElement();
    const wrapper = shallow(received);
    const children = wrapper.children();
    const allSpans = wrapper.find('span');
    const firstSpan = allSpans.first();
    const secondSpan = allSpans.at(1);

    expect(spy.calledWith()).toBeTruthy();
    expect(wrapper.name()).toBe('div');
    expect(wrapper.hasClass('wrapper')).toBeTruthy();
    expect(children).toHaveLength(2);
    expect(allSpans).toEqual(children);
    expect(firstSpan.hasClass('name')).toBeTruthy();
    expect(firstSpan.text()).toBe('John');
    expect(secondSpan.hasClass('age')).toBeTruthy();
    expect(secondSpan.text()).toBe('20');
  });
});
```
