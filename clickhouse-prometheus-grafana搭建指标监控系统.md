# 编译prom2click

# 修改prometheus配置

   新增如下配置：

   remote_write:
       - url: "http://localhost:9901/write"
   remote_read:
       - url: "http://localhost:9901/read"

# 启动Prom2click动prometheus

# 链接grafana