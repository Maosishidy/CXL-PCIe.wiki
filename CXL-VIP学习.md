# 1.CXL Vip的组成
![image](https://user-images.githubusercontent.com/51016787/157617628-1d5e936d-d2ac-4d3f-a709-8cb1cfb41b3e.png)
    由 CXL.io,CXL.mem,CXL.cache组成。
# 2.CXL VIP的连接
    可以Supports LPIF/PIPE SerDes Arch / Serial interface这三种连接
# 3. CXL Sequence api
    基于svt_cxl_subsystem_api_collection_sequence提供了众多API方便开发，具体怎么用未知，需要弄清楚。
    
![image](https://user-images.githubusercontent.com/51016787/157618626-be17071a-4605-43c5-82a1-b098a7d682e2.png)
# 4. CXL cfg
![image](https://user-images.githubusercontent.com/51016787/157618729-906b6936-fc52-498c-bd7d-c29ec703b6f1.png)
![image](https://user-images.githubusercontent.com/51016787/157618879-1e800f01-aa3f-4585-8bf5-32b0add10bd2.png)

     在config svt_cxl_subsystem_link_configuration时至少需要调用如下三个函数
     set_dut_type()
     set_cxl_subsystem_env_host_cfg()
     set_cxl_subsystem_env_device_cfg()
# 5. CXL status
![image](https://user-images.githubusercontent.com/51016787/157619965-ae60dded-4457-458f-a951-f35870831c41.png)
