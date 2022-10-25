# 编译prom2click

# 修改prometheus配置

   新增如下配置：

   remote_write:
       - url: "http://localhost:9901/write"
   remote_read:
       - url: "http://localhost:9901/read"

# 启动Prom2click动prometheus
   
nohup /home/SMFUser/project/project/prom2click/prom2click -web.address ":9901"  -ch.db metrics_test -ch.table metrics_smf_test -log.level error -ch.batch 8192  -ch.quantile 0.8 -ch.dsn "tcp://10.29.6.108:9001?username=default&password=5g@123&database=metrics_test&read_timeout=10&write_timeout=10" &

# 启动Prometheus
/home/SMFUser/project/project/Prometheus/prometheus --config.file=/home/SMFUser/project/project/Prometheus/prometheusclick.yml --web.listen-address=0.0.0.0:9902

# 链接grafana