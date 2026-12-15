> 目的是进一步学习使用 nuclei 的命令进行 poc 筛选扫描不同的目标

#### Nuclei 模板的类型

nuclei 是模板驱动的安全检测引擎，可以描述漏洞、错误配置、暴露、指纹/技术发现、认证问题、网络服务检查、DNS/SSL 检查、DAST 模糊测试等

#### 用于筛选模板的参数

部分参数如下

<img src="D:\blogs\【记录】\images\【记录】nuclei筛选poc\image-20261215164937396.png" alt="image-20261215164937396" style="zoom: 50%;" />

依据漏洞严重程度筛选

```
# info,low,medium,high,critical,unknown
nuclei -severity info,low
```

依据标签筛选

```
# 默认是 OR 关系
nuclei -tags wp,cve
```

**高级**的模板筛选功能

```
# 标签同时包含 cve 和 ssrf 的漏洞模板
nuclei -tc "contains(tags,'cve') && contains(tags,'ssrf')"
# 模板 ID 或标签中包含 xss 的漏洞模板
nuclei -tc "contains(id,'xss') || contains(tags,'xss')"
```



> -tc 基于DSL 表达式，支持
>
>  `&&`/`AND`，`||`/`OR`，`！`/`NOT`，`>=`，`<=`，`==`，`!=`，`contains(field, 'value')`
>
> -tc 支持的常见字段包括
>     id, name, description , tags, authors, severity, 
>
> ​    protocol, http_method, body,matcher_type, extractor_type

#### 实战举例

要求扫描目标是19年 wordpress 的目标

```
nuclei -u xxx -tags wp,wordpress -severity xx,xx \
-tx "(contain(tags,'wp')||contain(tags,'wordpress'))&&contain(tags,'cve')"
```

