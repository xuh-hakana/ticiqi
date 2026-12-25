# 提词器

提词器是一款本地需求记录及检视工具，提供目录检视、需求状态、记录归档等功能。此发布快照不含私有需求、日志、实机路径配置或真实测试资料。

## 本地运行（后端验证）

使用 Node.js 22 或更高版本，在单独的测试目录中启动：

```sh
node app/backend/server.js --root /path/to/test-project --data-dir /path/to/test-data
```

默认不自动导入日志。如需启用，请在本机自行配置 app/backend/record-sources.json；不要提交实际本机路径。

桌面源码启动方式：进入 app 目录，运行 npm install，再运行 npm start（需 Electron；本次仅验证了独立后端）。

前端运行资源及第三方授权说明随源码保留。
