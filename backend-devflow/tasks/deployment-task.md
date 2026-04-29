# 更新部署文件任务

## 1. 识别所需变更

- **输入**: 已完成并合并的PR，访问项目的 `deploy/` 目录和 `cicd.yaml` / `Jenkinsfile`
- **行动**: 根据代码变更，确定是否需要更新部署文件：
    - **新的环境变量**: `*-service.yaml` 文件是否需要新的 `env` 变量？
    - **依赖变更**: `pom.xml` 变更是否需要修改 `Jenkinsfile` 中的CI构建？
    - **新的微服务/模块**: 是否需要自己的 `*-svc.yaml` 和 `*-service.yaml`？
    - **基础设施变更**: 部署YAML中是否需要资源分配变更（CPU、内存）？

## 2. 更新配置文件

- 仔细编辑已识别的文件（`user-service.yaml`、`cicd.yaml` 等）
- 双重检查YAML语法以避免部署失败
- 如果添加新的环境变量，确保它们在所有环境中都添加了（`dev-ol`、`pre-ol`、`prod-ol`）

## 3. 记录和提交

- 创建新分支（例如 `chore/PQYO-1234-update-deployment-files`）
- 使用清晰的消息提交（例如 `chore(deploy): PQYO-1234 Add NEW_FEATURE_FLAG env var`）
- 创建Pull Request
- **输出**: 带有必要CI/CD和部署配置更新的PR
