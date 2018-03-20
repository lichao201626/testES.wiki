geneartor of ES6
function* () {
  yield ..
  return
}
例子是非伯纳且数列，普通函数实现这个数列由于只有一个返回值，只能返回一个数组。而使用generator函数之后可以在循环中返回一个数值,相当于返回多个值，直到done.
调用时可以使用next().value以及next().done来迭代。也可以使用for x of ge 的形式循环获得yield的值。
他的好处就是使异步代码摆脱callback地狱，显得同步化。promise是这个的语法糖，以及es7的async await都只是语法糖