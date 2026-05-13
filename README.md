# LIS 实验室核心管理系统

本系统是专为实现高效率、高安全性的临床实验室业务流转而自主设计的本地综合信息管理系统，完整覆盖了患者建档、开立医嘱、样本流转采集、实验结果录入及临床报告打印的闭环业务。

## 快速部署与启动

```bash
# 1. 安装项目运行所需的依赖组件
pip install -r requirements.txt

# 2. 执行数据库迁移以构建表结构
python lis_manager.py migrate

# 3. 启动本地管理端服务
python lis_manager.py runserver
```