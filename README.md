# 智能售卖机平台 🚀

<div align="center">

![Logo](dkd-vue/src/assets/logo/tech-logo.svg)

**基于Spring Boot + Vue 3的现代化智能售货机管理系统**

[![Java](https://img.shields.io/badge/Java-8+-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.5.15-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Vue](https://img.shields.io/badge/Vue-3.4.0-4FC08D.svg)](https://vuejs.org/)
[![Element Plus](https://img.shields.io/badge/Element%20Plus-2.4.3-409EFF.svg)](https://element-plus.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-blue.svg)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-6.0+-red.svg)](https://redis.io/)

[在线演示](https://demo.example.com) | [使用文档](https://docs.example.com) | [问题反馈](https://github.com/yourusername/smart-vending-platform/issues)

</div>

## 📖 项目简介

智能售卖机平台是一个专业的售货机运营管理系统，采用现代化的3D科技风UI设计，为售货机运营商提供全方位的设备管理、点位运营、数据分析等功能。系统支持自营模式、加盟模式和点位主分成模式等多种业务模式。
<img width="1860" height="923" alt="image" src="https://github.com/user-attachments/assets/4af1b266-9f7f-4a1b-959c-de2ebacb5d0c" />

### ✨ 核心特性

- 🎨 **3D科技风界面** - 采用现代化科技风格设计，提供沉浸式用户体验
- 🏗️ **微服务架构** - 基于Spring Boot微服务架构，支持分布式部署
- 📱 **响应式设计** - 完美适配PC、平板、手机等多种设备
- 🔐 **安全认证** - JWT令牌认证，细粒度权限控制
- 📊 **数据可视化** - 丰富的图表展示，实时监控运营数据
- 🚀 **高性能** - Redis缓存，数据库优化，支持高并发访问
- 🔧 **易维护** - 代码结构清晰，文档完善，易于二次开发

## 🏗️ 技术架构

### 后端技术栈

| 技术 | 版本 | 描述 |
|------|------|------|
| Spring Boot | 2.5.15 | 微服务开发框架 |
| Spring Security | 5.5.x | 安全认证框架 |
| MyBatis | 3.5.x | ORM持久化框架 |
| MySQL | 8.0+ | 关系型数据库 |
| Redis | 6.0+ | 内存数据库/缓存 |
| JWT | 0.9.1 | JSON Web Token认证 |
| Swagger | 3.0.0 | API文档生成 |
| Quartz | 2.3.x | 定时任务调度 |

### 前端技术栈

| 技术 | 版本 | 描述 |
|------|------|------|
| Vue | 3.4.0 | 渐进式JavaScript框架 |
| Element Plus | 2.4.3 | Vue 3组件库 |
| Vite | 5.0.4 | 现代化构建工具 |
| Pinia | 2.1.7 | Vue状态管理 |
| Vue Router | 4.2.5 | 路由管理 |
| Axios | 0.27.2 | HTTP客户端 |
| ECharts | 5.4.3 | 数据可视化图表 |

## 📁 项目结构

```
智能售卖机平台/
├── dkd-parent/                 # 后端父项目
│   ├── dkd-admin/             # 主应用启动模块
│   ├── dkd-common/            # 通用工具模块
│   ├── dkd-framework/         # 核心框架模块
│   ├── dkd-system/            # 系统管理模块
│   ├── dkd-manage/            # 核心业务模块
│   ├── dkd-quartz/            # 定时任务模块
│   ├── dkd-generator/         # 代码生成模块
│   └── sql/                   # 数据库脚本
├── dkd-vue/                   # 前端Vue项目
│   ├── src/
│   │   ├── api/               # API接口
│   │   ├── assets/            # 静态资源
│   │   ├── components/        # 公共组件
│   │   ├── layout/            # 布局组件
│   │   ├── router/            # 路由配置
│   │   ├── store/             # 状态管理
│   │   ├── utils/             # 工具函数
│   │   └── views/             # 页面组件
│   ├── package.json
│   └── vite.config.js
└── README.md
```

## 🚀 快速开始

### 环境要求

- **Java**: JDK 8+
- **Node.js**: 16.0+
- **MySQL**: 8.0+
- **Redis**: 6.0+
- **Maven**: 3.6+

### 1. 克隆项目

```bash
git clone https://github.com/yourusername/smart-vending-platform.git
cd smart-vending-platform
```

### 2. 数据库配置

创建数据库并导入初始数据：

```sql
-- 创建数据库
CREATE DATABASE dkd CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 导入数据
mysql -u root -p dkd < dkd-parent/sql/ry_20231130.sql
mysql -u root -p dkd < dkd-parent/sql/quartz.sql
```

### 3. 后端启动

```bash
cd dkd-parent

# 修改数据库配置
# 编辑 dkd-admin/src/main/resources/application-druid.yml
# 设置数据库连接信息

# 启动后端服务
mvn clean install
cd dkd-admin
mvn spring-boot:run
```

后端服务将在 `http://localhost:8080` 启动

### 4. 前端启动

```bash
cd dkd-vue

# 安装依赖
npm install
# 或使用 pnpm
pnpm install

# 启动开发服务器
npm run dev
```

前端服务将在 `http://localhost:80` 启动

### 5. 访问系统

- **前端地址**: http://localhost:80
- **后端接口**: http://localhost:8080
- **接口文档**: http://localhost:8080/swagger-ui/index.html

**默认账号**:
- 用户名: `admin`
- 密码: `admin123`

## 💼 功能模块

### 🏢 系统管理
- **用户管理** - 系统用户的创建、编辑、删除、权限分配
- **角色管理** - 角色权限配置，支持数据权限控制
- **菜单管理** - 动态菜单配置，按钮级权限控制
- **部门管理** - 部门层级管理，支持无限级树形结构
- **字典管理** - 系统字典维护，支持多级字典
- **参数配置** - 系统参数的配置和管理

### 🏪 售货机管理
- **设备管理** - 售货机设备的新增、编辑、状态监控
- **设备类型** - 不同型号售货机的规格管理
- **点位管理** - 售货机投放点位的地理信息管理
- **区域管理** - 运营区域的划分和管理
- **合作商管理** - 合作伙伴信息和分成比例管理

### 📦 商品管理
- **商品信息** - 商品基础信息、价格、库存管理
- **商品分类** - 商品分类体系管理
- **策略管理** - 商品销售策略和促销活动

### 🛠️ 运维管理
- **工单管理** - 设备维修、补货工单的创建和处理
- **工单类型** - 不同类型工单的配置和流程
- **人员管理** - 运维人员信息和工作分配
- **任务调度** - 自动补货、巡检等定时任务

### 📊 数据分析
- **订单统计** - 销售订单的统计分析
- **设备监控** - 设备运行状态实时监控
- **营收分析** - 收入、利润等财务数据分析
- **库存预警** - 库存不足自动预警

## 🎨 界面展示

### 登录页面
![登录页面](docs/images/login.png)

### 主控台
![主控台](docs/images/dashboard.png)

### 设备管理
![设备管理](docs/images/devices.png)

### 数据统计
![数据统计](docs/images/statistics.png)

## 🔧 配置说明

### 数据库配置

编辑 `dkd-admin/src/main/resources/application-druid.yml`:

```yaml
spring:
  datasource:
    druid:
      master:
        url: jdbc:mysql://localhost:3306/dkd?useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=convertToNull&useSSL=true&serverTimezone=GMT%2B8
        username: root
        password: 123456
```

### Redis配置

编辑 `dkd-admin/src/main/resources/application.yml`:

```yaml
spring:
  redis:
    host: localhost
    port: 6379
    database: 0
    password: # 如有密码请填写
```

### 文件存储配置

支持阿里云OSS存储，编辑配置文件中的OSS相关配置：

```yaml
dromara:
  x-file-storage:
    aliyun-oss:
      - platform: aliyun-oss-1
        access-key: your-access-key
        secret-key: your-secret-key
        end-point: oss-cn-beijing.aliyuncs.com
        bucket-name: your-bucket-name
```

## 📚 开发指南

### 后端开发

1. **新增模块**：在 `dkd-manage` 模块下创建对应的 controller、service、mapper
2. **数据库操作**：使用 MyBatis，配置文件位于 `resources/mapper/`
3. **权限控制**：使用 `@PreAuthorize` 注解进行方法级权限控制
4. **API文档**：使用 Swagger 注解自动生成API文档

### 前端开发

1. **新增页面**：在 `src/views/` 下创建 Vue 组件
2. **API调用**：在 `src/api/` 下定义接口方法
3. **路由配置**：在 `src/router/index.js` 中配置路由
4. **状态管理**：使用 Pinia 进行状态管理

### 代码生成

系统提供代码生成功能，可快速生成 CRUD 代码：

1. 访问系统管理 -> 代码生成
2. 导入数据表
3. 配置生成参数
4. 生成代码包

## 🚀 部署指南

### Docker部署

```bash
# 构建镜像
docker build -t smart-vending-platform .

# 运行容器
docker run -d -p 8080:8080 --name svp-backend smart-vending-platform
```

### 生产环境部署

1. **后端部署**：
   ```bash
   mvn clean package -Pprod
   java -jar dkd-admin/target/dkd-admin.jar
   ```

2. **前端部署**：
   ```bash
   npm run build:prod
   # 将 dist 目录部署到 Nginx
   ```

3. **Nginx配置**：
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           root /path/to/dist;
           try_files $uri $uri/ /index.html;
       }
       
       location /prod-api/ {
           proxy_pass http://localhost:8080/;
       }
   }
   ```

## 🤝 贡献指南

我们欢迎所有形式的贡献！请查看 [贡献指南](CONTRIBUTING.md) 了解详情。

### 提交代码

1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

### Bug报告

如果发现bug，请创建 [Issue](https://github.com/yourusername/smart-vending-platform/issues) 并提供：

- 详细的错误描述
- 复现步骤
- 期望的行为
- 实际的行为
- 系统环境信息

## 📄 开源协议

本项目基于 [MIT](LICENSE) 协议开源。

## 🙏 致谢

- [RuoYi](https://github.com/yangzongzhuan/RuoYi-Vue) - 基础框架
- [Element Plus](https://element-plus.org/) - UI组件库
- [Vue.js](https://vuejs.org/) - 前端框架
- [Spring Boot](https://spring.io/projects/spring-boot) - 后端框架

## 📞 联系我们

- **项目主页**: https://github.com/yourusername/smart-vending-platform
- **问题反馈**: https://github.com/yourusername/smart-vending-platform/issues
- **邮箱**: 534577268@qq.com

---

<div align="center">

**⭐ 如果这个项目对你有帮助，请给它一个 Star! ⭐**

Made with ❤️ by [Your Name](https://github.com/yourusername)

</div>
