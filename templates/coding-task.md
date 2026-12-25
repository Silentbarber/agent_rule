# 可复现代码任务模板

## 边界

- 目标
- 唯一写入文件
- 禁止修改范围
- 输入和输出
- 参数和默认值
- 兼容性约束

## 可复现性

- 输入顺序
- 随机种子
- source ID 和 SHA256
- 版本和环境
- manifest 和日志

## 验证

```text
python -m py_compile <file>
python <file> --help
<target test command>
<representative run>
```

## 报告

涉及文件、修改内容、验证命令和结果、输出位置、未完成事项、剩余风险。
