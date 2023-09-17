### 静态分析器Analyze
Analyze主要分析以下四种问题:
  1) 逻辑错误：访问空指针或未初始化的变量等；
  2) 内存管理错误：如内存泄漏等；
  3) 声明错误：从未使用过的变量；
  4) Api调用错误：未包含使用的库和框架。
<img width="1388" alt="截屏2023-09-17 14 30 55" src="https://github.com/shenchunxing/ios-performance-optimization/assets/13939220/ad46c508-c622-4cf5-b0fd-249ecee2026a">
注意：使用 Analyze 静态分析查找出来的泄漏点,称之为"可疑泄漏点".之所以称之为"可疑泄漏点",是因为这些点未必一定泄露,确认这些点是否泄露, 还要通过 Instruments 动态分析工具的 Leaks 和 Allocations 跟踪模板. Analyze 静态分析只是一个理论上的预测过程

### Allocations：监控内存分布
<img width="863" alt="截屏2023-09-17 14 15 53" src="https://github.com/shenchunxing/ios-performance-optimization/assets/13939220/ea4348b2-f0e7-4a6c-81e8-f31b33abad93">

### Leaks：查看内存泄露
<img width="820" alt="截屏2023-09-17 14 42 45" src="https://github.com/shenchunxing/ios-performance-optimization/assets/13939220/1d20bb7a-23b5-40f7-8bf5-c4797a830472">

- Call Tree:给出大概的内存泄露位置，一定的参考意义

- Hide System Libraries:过滤系统调用
- Invert Call Tree：反向输出调用树
- Seperate by Thread:按线程分开分析

