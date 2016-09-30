
所有的请求，请在HTTP头中放入`X-Judge-Server-Token`字段，值为token的sha256结果。

# 获取系统状态

-  URL `/ping`
-  Method `POST`

## 参数

 - 无参数

## 响应

```js
{
    "judger_version": [
        2,
        0,
        0
    ],
    "hostname": "d3765528134e",
    // cpu核数
    "cpu_core": 1,
    // cpu和内存使用率，百分比
    "cpu": 4.1,
    "memory": 24.5
}
```

# 判题

 - URL `/judge`
 - Method `POST`

 ## 参数
 
  - src，源码
  - language_config，参考languages.py中
  - submission_id，这个提交唯一的id
  - max_cpu_time 单位毫秒
  - max_memory 最大内存，单位字节
  - test_case_id

  ## 响应
  
```js
[
    {
        // cpu时间，毫秒
        "cpu_time": 1,
        // -1:WrongAnswer 0:Accepted 1:CPUTimeLimitExceeded 2:RealTimeLimitExceeded
        // 3:MemoryLimitExceeded 4:RuntimeError 5:SystemError
        "result": 0,
        // 内存，字节
        "memory": 12836864,
        // 实际时间，毫秒
        "real_time": 2,
        "signal": 0,
        "error": 0,
        "exit_code": 0,
        // 测试用例id
        "test_case": 1
    },
    {
        "cpu_time": 1,
        "result": 0,
        "memory": 12849152,
        "real_time": 1,
        "signal": 0,
        "error": 0,
        "exit_code": 0,
        "test_case": 2
    }
]
```

在编译错误的时候，返回

```js
{
	"err": "CompileError", 
	"data": "编译器的错误输出"
}
```

# 编译Special Judge

- URL `/compile_spj`
- Method `POST`

 ## 参数
 
  - src，源码
  - spj_version SpecialJudge的版本，用于决定是否要重新编译二进制
  - spj_compile_config，参考languages.py中
  - test_case_id

  ## 响应
  
```js
{
	"err": None, 
	"data": "success"
}
```

在编译错误的时候，返回

```js
{
	"err": "SPJCompileError", 
	"data": "编译器的错误输出"
}
```