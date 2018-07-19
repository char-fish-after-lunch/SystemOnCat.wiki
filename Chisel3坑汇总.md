* `Mem.apply`和`new Mem`的实现似乎不同。直接使用后者在仿真时可能导致key not found的内部错误。猜测`Mem.apply`在`new Mem`之外裹了一层别的操作，`new Mem`本身只是提供给chisel库内部使用的。
* `UInt`不支持修改其中某一位，要达到这个效果需要用`Vec(x.toBools)`转成`Vec`然后再用`asUInt`转回去。
* 信号（包括输入输出端口）没有初始化可以导致仿真时的内部错误。