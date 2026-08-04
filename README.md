# TT达人增长助手｜Portfolio MVP

一个无需登录、无需后端即可运行的静态网页版 MVP。

## 功能
- 企业 Context 录入与完整度提示
- 48 位公开达人示例数据
- 基于机器学习预计算结果的可解释达人排序
- 达人 × SKU 匹配
- Campaign GMV 情景
- 结构化合作 Brief
- 发布后广告诊断
- 方法与模型边界

## 部署到 GitHub Pages
1. 将本目录全部文件上传到 GitHub 仓库根目录。
2. 进入 `Settings → Pages`。
3. Source 选择 `GitHub Actions`。
4. 等待 `Deploy static portfolio MVP` 完成。

## 说明
浏览器 MVP 内嵌由 Python 机器学习模型预计算的达人概率与 GMV 输出，并在前端执行 Context-aware 排序。完整商业版应将模型部署在 Python 后端。
