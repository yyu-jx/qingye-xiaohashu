# 小哈书

这是一个使用 Java 17、Spring Boot 和 Maven 的多模块后端项目。

## 本地配置

在启动相应模块的终端或 IDE 运行配置中设置以下环境变量。仓库中的 Spring 配置保留了本地服务的默认地址。

| 对应服务 | 环境变量 |
| --- | --- |
| MySQL 和 Druid | `XIAOHASHU_MYSQL_USERNAME`、`XIAOHASHU_MYSQL_PASSWORD`（用户模块）、`XIAOHASHU_MYSQL_ENCRYPTED_PASSWORD` 和 `XIAOHASHU_DRUID_PUBLIC_KEY`（其余启用 Druid 密码解密的模块）、`XIAOHASHU_DRUID_USERNAME`、`XIAOHASHU_DRUID_PASSWORD` |
| Redis | `XIAOHASHU_REDIS_PASSWORD`（Redis 启用了认证时设置） |
| 阿里云短信 | `XIAOHASHU_SMS_ACCESS_KEY_ID`、`XIAOHASHU_SMS_ACCESS_KEY_SECRET`、`XIAOHASHU_SMS_SIGN_NAME`、`XIAOHASHU_SMS_TEMPLATE_CODE` |
| MinIO | `XIAOHASHU_MINIO_ACCESS_KEY`、`XIAOHASHU_MINIO_SECRET_KEY`、`XIAOHASHU_MINIO_ENDPOINT`（默认 `http://127.0.0.1:9000`） |
| 阿里云 OSS | `XIAOHASHU_OSS_ENDPOINT`、`XIAOHASHU_OSS_ACCESS_KEY_ID`、`XIAOHASHU_OSS_ACCESS_KEY_SECRET` |
| Nacos（对象存储模块） | `XIAOHASHU_OSS_NACOS_CONFIG_ADDR`、`XIAOHASHU_OSS_NACOS_DISCOVERY_ADDR`（默认使用本机 8848 端口） |
| XXL-JOB | `XIAOHASHU_XXL_JOB_ACCESS_TOKEN` |
| 搜索模块 | `XIAOHASHU_CANAL_USERNAME`、`XIAOHASHU_CANAL_PASSWORD`（Canal 启用了认证时设置）、`XIAOHASHU_SEARCH_DICT_PATH`（默认 `./ext-dict.txt`） |

启用 Druid 密码解密的模块使用配套的加密密码和公钥。使用 Leaf 发号器或 MyBatis Generator 时，将对应的 `leaf.properties.example` 或 `generatorConfig.xml.example` 复制到同目录，去掉 `.example` 后缀，再填写本地 JDBC 凭据。Git 会忽略这些本地配置文件。
