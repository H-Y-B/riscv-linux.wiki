# 中断实现

ref link: 
* https://blog.csdn.net/yhb1047818384/article/details/87561501
* https://github.com/riscv/riscv-plic-spec/blob/master/riscv-plic.adoc
* https://www.cnblogs.com/arnoldlu/p/8659981.html



1. 中断处理入口程序：

	do_IRQ(struct pt_regs *regs)

2. 时钟中断、软件中断、外部中断

	* riscv_timer_interrupt()
	* riscv_software_interrupt()
	* handle_arch_irq(regs)

3. 外部中断处理函数

	* 外部中断处理函数指针 handle_arch_irq 声明 in kernel/irq/handle.c
	* 函数set_handle_irq 赋值给 该指针赋值，即设置外部中断处理函数

4. PLIC in drivers/irachip/irq-sifive-plic.c

	* 函数plic_init 负责外部中断的初始化
	* 

5. 处理外部中断 

	* plic_handle_irq
	* 

6. 硬件中断号和虚拟中断号
  
	在SOC中，通常内部会有多个中断控制器，每个中断控制器都会对应多个中断号，而硬件中断号在不同的中断控制器上是会重复编码的，仅用硬件中断号并不能唯一的标识一个外部中断，这就引入了虚拟中断号的概念。

	kernel提供了 irq_domain的管理框架，将hwirq映射到虚拟中断号上。

	每一个中断控制器都需要注册一个irq——domain。

	映射类型：
	* 线性映射  函数：irq_domain_add_linear
	* 树映射    函数：ira_domain_add_tree
	* 不映射    函数：irq_domain_add_nomap




# 设备树

	interrupt-cells = <2>  表示每个中断指示符都有两个cell；
	
	比如，
	* 第一个cell来编码中断线号
	* 第二个cell编码标志位，如高/低电平、边缘/水平触发



	1. interrupt-parent=<&xxxx> 表示用哪一个中断控制器里的中断
	2. interrupts=<>   要用到cell属性，有interrupt-parent对应的中断控制器中的interrupt-cells属性决定
	3. interrupt-extended=<>  既可以指定interrupt-parent，也可以指定interrupts


	interrupt-controller; 带有该属性的节点表示此设备是一个中断控制器


