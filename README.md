<div align="center">

# 瑞吉外卖 · ruiji-TakeOut

黑马程序员 Spring Boot 课程「瑞吉外卖」的练手实现：管理端维护员工、分类和菜品，移动端 H5 完成点餐下单。

![Java](https://img.shields.io/badge/Java-11-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.6.7-6DB33F?logo=springboot&logoColor=white)
![MyBatis-Plus](https://img.shields.io/badge/MyBatis--Plus-3.5.1-1F6FEB)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)

<img src="docs/images/admin-dish.png" width="800" alt="管理端：菜品管理">

<img src="docs/images/front-home.png" width="195" alt="移动端：点餐首页"> <img src="docs/images/front-flavor.png" width="195" alt="移动端：选择规格"> <img src="docs/images/front-order.png" width="195" alt="移动端：确认订单"> <img src="docs/images/front-success.png" width="195" alt="移动端：下单成功">

</div>

> [!NOTE]
> 这是 2022 年 5 月的个人学习项目，部分功能没有做完，不要直接用于生产环境。前端页面、示例数据和图片来自课程资料，权利归原权利人所有。

## 目录

- [功能](#功能)
- [技术栈](#技术栈)
- [运行项目](#运行项目)
- [配置说明](#配置说明)
- [项目结构](#项目结构)
- [已知限制](#已知限制)

## 功能

| 模块 | 已实现 |
| --- | --- |
| 员工 | 登录、退出、新增、分页查询、编辑、启用 / 禁用 |
| 分类 | 新增、修改、分页查询 |
| 菜品 | 新增、修改、分页查询，口味维护，图片上传 |
| 套餐 | 分页查询 |
| 移动端登录 | 手机号 + 验证码，新手机号自动注册 |
| 点餐 | 按分类浏览菜品和套餐、选择口味、加入和清空购物车 |
| 地址 | 新增、列表、设为默认 |
| 订单 | 提交订单 |

实现上用到的几个点：

- `LoginCheckFilter` 统一拦截未登录请求，管理端和移动端共用
- `MetaObjectHandler` 自动填充创建人、更新人和时间，当前用户 ID 通过 `ThreadLocal` 传递
- `JacksonObjectMapper` 把 `Long` 型 ID 转成字符串，避免前端丢失精度
- 移动端菜品列表用 Redis 缓存 60 分钟
- Flyway 在启动时自动建表并导入示例数据

## 技术栈

- **后端**：Spring Boot 2.6.7、MyBatis-Plus 3.5.1、Flyway、Redis、Lombok、fastjson 2
- **管理端**：Vue 2 + Element UI
- **移动端**：Vue 2 + Vant

前端是静态页面，放在 `src/main/resources/static`，随后端一起启动，不需要单独构建。

## 运行项目

**环境要求**：JDK 11 或 17、MySQL、Redis（本机 6379 端口，无密码）。JDK 21 及以上无法编译，因为项目使用的 Lombok 版本较旧。

1. 克隆项目

   ```bash
   git clone https://github.com/GnaixEuy/ruiji-TakeOut.git && cd ruiji-TakeOut
   ```

2. 创建数据库，只需要空库，表和示例数据会在首次启动时自动导入

   ```sql
   CREATE DATABASE ruijiTakeOut DEFAULT CHARACTER SET utf8mb4;
   ```

3. 复制配置模板，在 `.env.dev` 里填写自己的 MySQL 账号和密码。这个文件已被 Git 忽略

   ```bash
   cp .env .env.dev
   ```

4. 在项目根目录启动。`REGGIE_PATH` 是图片目录，末尾的 `/` 不能省略

   ```bash
   REGGIE_PATH="$PWD/src/main/resources/static/images/" sh mvnw spring-boot:run
   ```

5. 打开页面

   | 端 | 地址 | 登录方式 |
   | --- | --- | --- |
   | 管理端 | <http://localhost:8080/backend/index.html> | `admin` / `123456` |
   | 移动端 | <http://localhost:8080/front/index.html> | 任意手机号，验证码看后端日志中的 `code=` |

   移动端建议用浏览器的手机模式打开。

## 配置说明

`.env.dev` 中的变量：

| 变量 | 说明 |
| --- | --- |
| `MYSQL_HOST`、`MYSQL_PORT` | MySQL 地址和端口 |
| `DATABASE_NAME` | 数据库名，默认 `ruijiTakeOut` |
| `MYSQL_USER_NAME`、`MYSQL_PASSWORD` | MySQL 账号和密码 |
| `APPLICATION_PORT` | 后端端口，默认 `8080` |
| `ALIYUN_ACCESSKEYID`、`ALIYUN_SECRET` | 阿里云短信密钥。短信发送目前已注释，可以留空 |

Redis 地址和图片目录写在 `application*.yml` 里，可以用环境变量 `SPRING_REDIS_HOST`、`SPRING_REDIS_PORT`、`SPRING_REDIS_PASSWORD` 和 `REGGIE_PATH` 覆盖。

## 项目结构

```text
src/main
├── java/cn/limitless/ruijitakeout
│   ├── config        # MyBatis-Plus、Redis、Web 配置
│   ├── controller    # 接口
│   ├── dao           # MyBatis-Plus Mapper
│   ├── dto / vo      # 传输对象、统一返回结果
│   ├── entity        # 数据表实体
│   ├── exception     # 业务异常
│   ├── filter        # 登录校验
│   ├── handler       # 全局异常、字段自动填充
│   ├── mapper        # Jackson 序列化配置
│   ├── service       # 业务逻辑
│   └── utils         # 短信、验证码等工具
└── resources
    ├── db/migration  # Flyway 建表和示例数据
    └── static
        ├── backend   # 管理端页面
        ├── front     # 移动端页面
        └── images    # 菜品图片
```

## 已知限制

**页面上有入口，但后端没有实现**

- 管理端：订单列表、详情和状态修改，菜品删除和起售 / 停售，套餐编辑和起售 / 停售
- 移动端：历史订单、再来一单、购物车减少数量、修改和删除地址、套餐详情、退出登录

**已知问题**

- 新增、删除套餐会报错：前后端字段名不一致（`setmealDishes` 与 `setMealDishes`），实体字段与表列名也对不上
- 购物车不能正确区分套餐，原因同样是字段名不一致（`setmealId` 与 `setMealId`）
- 只要存在任意套餐，所有分类都无法删除
- 订单总额会舍去小数，例如 10.50 元记为 10.00 元
- 新增或修改菜品后没有清除缓存，移动端最多要等 60 分钟才能看到变化
- 密码使用未加盐的 MD5，登录接口的返回结果还包含密码摘要
