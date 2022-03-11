# 1. Dut instance
  创建一个tb_pcie_dut_inst.sv文件用于例化待测的dut。文件中主要是dut u_dut的例化，dut中的信号全部用wire进行连接。

# 2. 复制Marco文件宏到当前目录下
  在/eda/vip目录下去找一个叫hdl_interconnect_macros.sv的文件，并复制到当前目录下。该文件可以到vip的example目录下去copy

# 3. Vip instance
  例化Vip开始创建VIP的port