## 什么是XListener？

XListener是观察者模型的实现。 可以让开发者用最简单的方式写出各种Listener。 它主要目的是替换EventBus。

## 特点
* 使用模板类方式让开发者省去了编写addXXXListener() removeXXXListener() notifyXXXListener() 这样的样板代码
* 使用代码生成方式保证Listener的调用速度， 和类型检查不失效。
* 非常小的代价。 只有一个类模板， 一个预处理代码生成类。