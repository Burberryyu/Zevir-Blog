# 网课分销管理系统 - Webman 重构业务文档

> **版本**: v9.0 推送通知完善版  
> **日期**: 2026-05-09  
> **框架**: Webman + ThinkORM + Redis + PostgreSQL 12+  
> **架构**: RESTful API + RBAC 权限 + 统一响应格式  
> **分层**: Controller → Logic → Model → Validate (参照 SaiAdmin)  
> **更新**: 完善用户自行开通推送通知功能，统一布尔字段命名规范和 status 字段注释

---

## 目录

1. [系统概述](#1-系统概述)
2. [API 响应规范](#2-api-响应规范)
3. [角色与权限](#3-角色与权限)
4. [数据库设计](#4-数据库设计)
5. [API 接口清单](#5-api-接口清单)
6. [系统管理模块](#6-系统管理模块)
7. [核心业务流程](#7-核心业务流程)
8. [价格计算规则](#8-价格计算规则)
9. [系统配置](#9-系统配置)
10. [技术架构](#10-技术架构)

---

## 1. 系统概述

### 1.1 系统定位

**网课订单分销管理后台**，核心功能：
- 对接上游网课平台，自动同步商品
- 用户下单后自动对接上游完成服务
- 代理发展下线，层级分销
- 余额充值、卡密充值、在线支付
- 完整的公告、工单、推送体系
- 支持下游系统通过 API 对接本系统

### 1.2 货币体系

| 货币 | 字段 | 用途 |
|------|------|------|
| 积分（余额） | `balance` | 购买网课、代理充值、扣费等 |
| 金币 | `coin` | 小店购买虚拟商品（本期不做） |

### 1.3 字段命名规范

| 规范 | 示例 | 禁止 |
|------|------|------|
| 主键 | `id` | `uid`, `oid`, `cid` |
| 创建时间 | `created_at` | `addtime`, `time` |
| 更新时间 | `updated_at` | `endtime`, `updatetime` |
| 删除时间 | `deleted_at` | - |
| 用户 ID | `user_id` | `uid` |
| 状态 | `status` | `active`, `state` |
| 价格 | `price` | `fees`, `money` |
| 货源 ID | `supplier_id` | `huoyuan_id`, `hid` |
| 商品 ID | `product_id` | `cid`, `goods_id` |
| 订单 ID | `order_id` | `oid`, `yid` |

**命名原则**：
- 全部小写 + 下划线分隔
- 简洁明了，中国人看着舒服
- 不用拼音，不用缩写
- 外键统一加 `_id` 后缀
- 布尔字段用 `is_` 或 `has_` 前缀

---

## 2. API 响应规范

### 2.1 统一响应格式

**成功响应**：
```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "id": 1,
        "nickname": "张三",
        "email": "user@example.com",
        "balance": 100.00,
        "status": 1,
        "created_at": "2026-05-09 10:00:00"
    }
}
```

**失败响应**：
```json
{
    "code": 1,
    "msg": "用户名不存在",
    "data": {}
}
```

**列表响应**：
```json
{
    "code": 0,
    "msg": "success",
    "data": {
        "total": 100,
        "list": [
            {
                "id": 1,
                "nickname": "张三",
                "email": "user@example.com",
                "balance": 50.00,
                "status": 1,
                "created_at": "2026-05-09 10:00:00"
            }
        ]
    }
}
```

### 2.2 响应字段规范

| 字段 | 类型 | 说明 |
|------|------|------|
| `code` | int | 状态码：0=成功，非 0=失败 |
| `msg` | string | 提示信息 |
| `data` | object/array | 数据内容，失败时返回空对象 `{}` |

### 2.3 分页参数

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `page` | int | 否 | 1 | 页码 |
| `per_page` | int | 否 | 10 | 每页条数 |

### 2.4 HTTP 状态码

| 状态码 | 说明 |
|--------|------|
| 200 | 成功 |
| 400 | 参数错误 |
| 401 | 未登录 |
| 403 | 无权限 |
| 404 | 不存在 |
| 500 | 服务器错误 |

---

## 3. 角色与权限

### 3.1 RBAC 权限模型

**核心表**：
- `users` - 用户表
- `roles` - 角色表
- `permissions` - 权限表
- `user_roles` - 用户角色关联表（支持多角色）
- `role_permissions` - 角色权限关联表

### 3.2 用户可分配多个角色

```
用户 A → [角色 1: 管理员，角色 2: 审核员]
用户 B → [角色 3: 代理]
用户 C → [角色 4: 普通用户]
```

**权限合并**：用户最终权限 = 所有角色权限的并集

### 3.3 权限标识规范

格式：`模块。操作`

示例：
- `user.view` - 查看用户
- `user.create` - 创建用户
- `user.update` - 编辑用户
- `user.delete` - 删除用户
- `order.view` - 查看订单
- `product.sync` - 同步商品

### 3.4 预置角色

| 角色 | 标识 | 说明 |
|------|------|------|
| 超级管理员 | `super_admin` | 全部权限 |
| 普通用户 | `user` | 个人账户、下单 |

---

## 4. 数据库设计

> **规范**：PostgreSQL 12+、统一时间字段、软删除

### 4.1 用户表 `users`

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    nickname VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    avatar VARCHAR(500),
    balance DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    coin DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    rate DECIMAL(5, 2) NOT NULL DEFAULT 1.00,
    parent_id BIGINT NOT NULL DEFAULT 0,
    invite_code VARCHAR(20) UNIQUE,
    api_key VARCHAR(64),
    enable_api BOOLEAN NOT NULL DEFAULT FALSE,
    allowed_ips JSONB DEFAULT '[]'::jsonb,
    total_recharge DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    is_cross_recharge BOOLEAN NOT NULL DEFAULT FALSE,
    notify_settings JSONB,
    push_token VARCHAR(500),
    status SMALLINT NOT NULL DEFAULT 1,
    last_login_at TIMESTAMP,
    last_login_ip VARCHAR(50),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_users_parent_id ON users(parent_id);
CREATE INDEX idx_users_status ON users(status);
CREATE INDEX idx_users_deleted_at ON users(deleted_at);
CREATE INDEX idx_users_rate ON users(rate);
CREATE INDEX idx_users_invite_code ON users(invite_code);

COMMENT ON TABLE users IS '用户表';
COMMENT ON COLUMN users.nickname IS '昵称';
COMMENT ON COLUMN users.email IS '邮箱（登录账号）';
COMMENT ON COLUMN users.balance IS '积分余额';
COMMENT ON COLUMN users.coin IS '金币余额';
COMMENT ON COLUMN users.rate IS '代理费率';
COMMENT ON COLUMN users.parent_id IS '上级用户 ID';
COMMENT ON COLUMN users.invite_code IS '邀请码';
COMMENT ON COLUMN users.api_key IS 'API 密钥';
COMMENT ON COLUMN users.enable_api IS '启用 API';
COMMENT ON COLUMN users.allowed_ips IS '允许 IP 列表';
COMMENT ON COLUMN users.total_recharge IS '累计充值';
COMMENT ON COLUMN users.is_cross_recharge IS '跨户充值';
COMMENT ON COLUMN users.notify_settings IS '通知设置';
COMMENT ON COLUMN users.push_token IS '推送 Token';
COMMENT ON COLUMN users.status IS '状态：1=启用 0=禁用';
COMMENT ON COLUMN users.last_login_at IS '最后登录时间';
COMMENT ON COLUMN users.last_login_ip IS '最后登录 IP';
COMMENT ON COLUMN users.deleted_at IS '删除时间（软删除）';
```

### 4.2 角色表 `roles`

```sql
CREATE TABLE roles (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    slug VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(200),
    sort INTEGER NOT NULL DEFAULT 0,
    status SMALLINT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_roles_slug ON roles(slug);
CREATE INDEX idx_roles_status ON roles(status);
CREATE INDEX idx_roles_deleted_at ON roles(deleted_at);

COMMENT ON TABLE roles IS '角色表';
COMMENT ON COLUMN roles.name IS '角色名称';
COMMENT ON COLUMN roles.slug IS '标识';
COMMENT ON COLUMN roles.description IS '描述';
COMMENT ON COLUMN roles.sort IS '排序';
COMMENT ON COLUMN roles.status IS '状态：1=启用 0=禁用';
```

### 4.3 权限表 `permissions`

```sql
CREATE TABLE permissions (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    type VARCHAR(20) NOT NULL DEFAULT 'menu',
    parent_id BIGINT NOT NULL DEFAULT 0,
    icon VARCHAR(100),
    path VARCHAR(200),
    sort INTEGER NOT NULL DEFAULT 0,
    description VARCHAR(200),
    status SMALLINT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_permissions_slug ON permissions(slug);
CREATE INDEX idx_permissions_parent_id ON permissions(parent_id);
CREATE INDEX idx_permissions_type ON permissions(type);
CREATE INDEX idx_permissions_deleted_at ON permissions(deleted_at);

COMMENT ON TABLE permissions IS '权限表';
COMMENT ON COLUMN permissions.name IS '权限名称';
COMMENT ON COLUMN permissions.slug IS '权限标识';
COMMENT ON COLUMN permissions.type IS '类型：menu=菜单 button=按钮';
COMMENT ON COLUMN permissions.parent_id IS '父权限 ID';
COMMENT ON COLUMN permissions.icon IS '图标';
COMMENT ON COLUMN permissions.path IS '路径';
```

### 4.4 用户角色表 `user_roles`

```sql
CREATE TABLE user_roles (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    role_id BIGINT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, role_id)
);

CREATE INDEX idx_user_roles_user_id ON user_roles(user_id);
CREATE INDEX idx_user_roles_role_id ON user_roles(role_id);

COMMENT ON TABLE user_roles IS '用户角色表';
COMMENT ON COLUMN user_roles.user_id IS '用户 ID';
COMMENT ON COLUMN user_roles.role_id IS '角色 ID';
```

### 4.5 角色权限表 `role_permissions`

```sql
CREATE TABLE role_permissions (
    id BIGSERIAL PRIMARY KEY,
    role_id BIGINT NOT NULL,
    permission_id BIGINT NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(role_id, permission_id)
);

CREATE INDEX idx_role_permissions_role_id ON role_permissions(role_id);
CREATE INDEX idx_role_permissions_permission_id ON role_permissions(permission_id);

COMMENT ON TABLE role_permissions IS '角色权限表';
COMMENT ON COLUMN role_permissions.role_id IS '角色 ID';
COMMENT ON COLUMN role_permissions.permission_id IS '权限 ID';
```

### 4.6 菜单表 `menus`

```sql
CREATE TABLE menus (
    id BIGSERIAL PRIMARY KEY,
    parent_id BIGINT NOT NULL DEFAULT 0,
    name VARCHAR(50) NOT NULL,
    icon VARCHAR(100),
    path VARCHAR(200),
    component VARCHAR(200),
    type VARCHAR(20) NOT NULL DEFAULT 'menu',
    permission VARCHAR(100),
    sort INTEGER NOT NULL DEFAULT 0,
    visible BOOLEAN NOT NULL DEFAULT TRUE,
    status SMALLINT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_menus_parent_id ON menus(parent_id);
CREATE INDEX idx_menus_type ON menus(type);
CREATE INDEX idx_menus_status ON menus(status);
CREATE INDEX idx_menus_deleted_at ON menus(deleted_at);

COMMENT ON TABLE menus IS '菜单表';
COMMENT ON COLUMN menus.parent_id IS '父菜单 ID';
COMMENT ON COLUMN menus.name IS '名称';
COMMENT ON COLUMN menus.icon IS '图标';
COMMENT ON COLUMN menus.path IS '路径';
COMMENT ON COLUMN menus.component IS '组件';
COMMENT ON COLUMN menus.type IS '类型：menu=菜单 button=按钮 link=外链';
COMMENT ON COLUMN menus.permission IS '权限标识';
COMMENT ON COLUMN menus.sort IS '排序';
COMMENT ON COLUMN menus.is_visible IS '可见';
```

### 4.7 字典类型表 `dict_types`

```sql
CREATE TABLE dict_types (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(100) NOT NULL UNIQUE,
    description VARCHAR(200),
    status SMALLINT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_dict_types_type ON dict_types(type);
CREATE INDEX idx_dict_types_status ON dict_types(status);
CREATE INDEX idx_dict_types_deleted_at ON dict_types(deleted_at);

COMMENT ON TABLE dict_types IS '字典类型表';
COMMENT ON COLUMN dict_types.name IS '字典名称';
COMMENT ON COLUMN dict_types.type IS '字典类型';
COMMENT ON COLUMN dict_types.description IS '描述';
```

### 4.8 字典数据表 `dict_data`

```sql
CREATE TABLE dict_data (
    id BIGSERIAL PRIMARY KEY,
    dict_type_id BIGINT NOT NULL,
    label VARCHAR(100) NOT NULL,
    value VARCHAR(100) NOT NULL,
    sort INTEGER NOT NULL DEFAULT 0,
    status SMALLINT NOT NULL DEFAULT 1,
    remark VARCHAR(200),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_dict_data_dict_type_id ON dict_data(dict_type_id);
CREATE INDEX idx_dict_data_status ON dict_data(status);
CREATE INDEX idx_dict_data_deleted_at ON dict_data(deleted_at);

COMMENT ON TABLE dict_data IS '字典数据表';
COMMENT ON COLUMN dict_data.dict_type_id IS '字典类型 ID';
COMMENT ON COLUMN dict_data.label IS '标签';
COMMENT ON COLUMN dict_data.value IS '值';
COMMENT ON COLUMN dict_data.sort IS '排序';
COMMENT ON COLUMN dict_data.remark IS '备注';
```

### 4.9 等级表 `grades`

```sql
CREATE TABLE grades (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    rate DECIMAL(5, 2) NOT NULL,
    modify_fee DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    open_fee DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    initial_recharge DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    can_add_client BOOLEAN NOT NULL DEFAULT FALSE,
    is_auto_recharge_on_modify BOOLEAN NOT NULL DEFAULT FALSE,
    sort INTEGER NOT NULL DEFAULT 0,
    status SMALLINT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_grades_rate ON grades(rate);
CREATE INDEX idx_grades_status ON grades(status);
CREATE INDEX idx_grades_deleted_at ON grades(deleted_at);

COMMENT ON TABLE grades IS '等级表';
COMMENT ON COLUMN grades.name IS '等级名称';
COMMENT ON COLUMN grades.rate IS '费率';
COMMENT ON COLUMN grades.modify_fee IS '改价手续费';
COMMENT ON COLUMN grades.open_fee IS '开户手续费';
COMMENT ON COLUMN grades.initial_recharge IS '开户时自动充值金额';
COMMENT ON COLUMN grades.can_add_client IS '可添加客户';
COMMENT ON COLUMN grades.auto_recharge_on_modify IS '改价自动充值';
COMMENT ON COLUMN grades.sort IS '排序';
COMMENT ON COLUMN grades.status IS '状态：1=启用 0=禁用';
```

### 4.10 分类表 `categories`

```sql
CREATE TABLE categories (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description VARCHAR(500),
    is_pinned BOOLEAN NOT NULL DEFAULT FALSE,
    sort INTEGER NOT NULL DEFAULT 0,
    status SMALLINT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_categories_status ON categories(status);
CREATE INDEX idx_categories_is_pinned_sort ON categories(is_pinned, sort);
CREATE INDEX idx_categories_deleted_at ON categories(deleted_at);

COMMENT ON TABLE categories IS '分类表';
COMMENT ON COLUMN categories.name IS '分类名称';
COMMENT ON COLUMN categories.description IS '说明';
COMMENT ON COLUMN categories.is_pinned IS '是否置顶';
COMMENT ON COLUMN categories.sort IS '排序';
COMMENT ON COLUMN categories.status IS '状态';
```

### 4.11 商品表 `products`

```sql
CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    supplier_id BIGINT NOT NULL,
    category_id BIGINT NOT NULL,
    source_id VARCHAR(100) NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    calc_operator VARCHAR(5) NOT NULL DEFAULT '*',
    capabilities JSONB DEFAULT '[]'::jsonb,
    docking BIGINT NOT NULL DEFAULT 0,
    status SMALLINT NOT NULL DEFAULT 1,
    sort INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    UNIQUE(source_id, supplier_id)
);

CREATE INDEX idx_products_supplier_id ON products(supplier_id);
CREATE INDEX idx_products_category_id ON products(category_id);
CREATE INDEX idx_products_status ON products(status);
CREATE INDEX idx_products_deleted_at ON products(deleted_at);
CREATE INDEX idx_products_source_id ON products(source_id);

COMMENT ON TABLE products IS '商品表';
COMMENT ON COLUMN products.supplier_id IS '货源 ID';
COMMENT ON COLUMN products.category_id IS '分类 ID';
COMMENT ON COLUMN products.source_id IS '上游商品 ID';
COMMENT ON COLUMN products.name IS '商品名称';
COMMENT ON COLUMN products.description IS '商品说明';
COMMENT ON COLUMN products.price IS '基础价格';
COMMENT ON COLUMN products.calc_operator IS '运算符：* 或 +';
COMMENT ON COLUMN products.capabilities IS '支持的操作：brush/stop/fast_brush/change_password';
COMMENT ON COLUMN products.docking IS '对接货源 ID，0=不自动对接';
COMMENT ON COLUMN products.status IS '状态：0=下架 1=上架';
COMMENT ON COLUMN products.sort IS '排序';
```

### 4.12 货源表 `suppliers`

```sql
CREATE TABLE suppliers (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    base_url VARCHAR(255) NOT NULL,
    username VARCHAR(100) NOT NULL,
    password VARCHAR(255) NOT NULL,
    token VARCHAR(500),
    allowed_ips VARCHAR(100),
    cookie TEXT,
    balance DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    status SMALLINT NOT NULL DEFAULT 1,
    is_auto_sync BOOLEAN NOT NULL DEFAULT FALSE,
    last_sync_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_suppliers_status ON suppliers(status);
CREATE INDEX idx_suppliers_is_auto_sync ON suppliers(is_auto_sync);
CREATE INDEX idx_suppliers_deleted_at ON suppliers(deleted_at);

COMMENT ON TABLE suppliers IS '货源表';
COMMENT ON COLUMN suppliers.name IS '货源名称';
COMMENT ON COLUMN suppliers.base_url IS 'API 地址';
COMMENT ON COLUMN suppliers.username IS '账号';
COMMENT ON COLUMN suppliers.password IS '密码';
COMMENT ON COLUMN suppliers.token IS 'Token';
COMMENT ON COLUMN suppliers.allowed_ips IS 'IP 限制';
COMMENT ON COLUMN suppliers.cookie IS 'Cookie';
COMMENT ON COLUMN suppliers.balance IS '余额';
COMMENT ON COLUMN suppliers.status IS '状态';
COMMENT ON COLUMN suppliers.is_auto_sync IS '自动同步';
COMMENT ON COLUMN suppliers.last_sync_at IS '最后同步时间';
```

### 4.13 同步配置表 `sync_configs`

```sql
CREATE TABLE sync_configs (
    id BIGSERIAL PRIMARY KEY,
    supplier_ids VARCHAR(500) NOT NULL,
    price_rate JSONB,
    category_price JSONB,
    skip_rule JSONB,
    skip_enabled BOOLEAN NOT NULL DEFAULT FALSE,
    replace_rule JSONB,
    replace_enabled BOOLEAN NOT NULL DEFAULT FALSE,
    price_align SMALLINT NOT NULL DEFAULT 1,
    clone_enabled BOOLEAN NOT NULL DEFAULT FALSE,
    auto_delete_months INTEGER NOT NULL DEFAULT 0,
    sync_interval INTEGER NOT NULL DEFAULT 300,
    enable_push BOOLEAN NOT NULL DEFAULT FALSE,
    push_url VARCHAR(500),
    enable_sync_price BOOLEAN NOT NULL DEFAULT FALSE,
    enable_sync_desc BOOLEAN NOT NULL DEFAULT FALSE,
    enable_sync_name BOOLEAN NOT NULL DEFAULT FALSE,
    enable_sync_status BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_sync_configs_deleted_at ON sync_configs(deleted_at);

COMMENT ON TABLE sync_configs IS '同步配置表';
COMMENT ON COLUMN sync_configs.supplier_ids IS '货源 ID 列表';
COMMENT ON COLUMN sync_configs.price_rate IS '价格倍数 JSON';
COMMENT ON COLUMN sync_configs.category_price IS '分类价格 JSON';
COMMENT ON COLUMN sync_configs.skip_rule IS '跳过规则 JSON';
COMMENT ON COLUMN sync_configs.skip_enabled IS '跳过规则开关';
COMMENT ON COLUMN sync_configs.replace_rule IS '替换规则 JSON';
COMMENT ON COLUMN sync_configs.replace_enabled IS '替换规则开关';
COMMENT ON COLUMN sync_configs.price_align IS '价格对齐：0=只涨不降 1=强制对齐';
COMMENT ON COLUMN sync_configs.clone_enabled IS '克隆自动启用';
COMMENT ON COLUMN sync_configs.auto_delete_months IS '月未上架自动删除';
COMMENT ON COLUMN sync_configs.sync_interval IS '同步间隔 (秒)';
COMMENT ON COLUMN sync_configs.enable_push IS '推送开关';
COMMENT ON COLUMN sync_configs.push_url IS '推送地址';
COMMENT ON COLUMN sync_configs.enable_sync_price IS '同步价格';
COMMENT ON COLUMN sync_configs.enable_sync_desc IS '同步说明';
COMMENT ON COLUMN sync_configs.enable_sync_name IS '同步名称';
COMMENT ON COLUMN sync_configs.enable_sync_status IS '同步状态';
```

### 4.14 接口类型模板表 `interface_types`

```sql
CREATE TABLE interface_types (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    slug VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(255),
    auth_params_schema JSONB,
    sort INTEGER NOT NULL DEFAULT 100,
    status SMALLINT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_interface_types_slug ON interface_types(slug);
CREATE INDEX idx_interface_types_status ON interface_types(status);
CREATE INDEX idx_interface_types_deleted_at ON interface_types(deleted_at);

COMMENT ON TABLE interface_types IS '接口类型模板表';
COMMENT ON COLUMN interface_types.name IS '接口类型名称（如 29 通用、ikun、Dick）';
COMMENT ON COLUMN interface_types.slug IS '接口类型标识（英文唯一）';
COMMENT ON COLUMN interface_types.description IS '描述说明';
COMMENT ON COLUMN interface_types.auth_params_schema IS '认证参数配置模板 JSON（如 uid, key, token）';
COMMENT ON COLUMN interface_types.sort IS '排序';
COMMENT ON COLUMN interface_types.status IS '状态：1=启用 0=禁用';
```

### 4.15 接口配置表 `interface_configs`

```sql
CREATE TABLE interface_configs (
    id BIGSERIAL PRIMARY KEY,
    type_id BIGINT NOT NULL,
    name VARCHAR(50) NOT NULL,
    action VARCHAR(30) NOT NULL,
    method VARCHAR(10) NOT NULL DEFAULT 'POST',
    path VARCHAR(255) NOT NULL,
    request_params_schema JSONB,
    response_mapping JSONB,
    is_enabled BOOLEAN NOT NULL DEFAULT TRUE,
    sort INTEGER NOT NULL DEFAULT 0,
    remark VARCHAR(255),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    UNIQUE(type_id, action)
);

CREATE INDEX idx_interface_configs_type_id ON interface_configs(type_id);
CREATE INDEX idx_interface_configs_action ON interface_configs(action);
CREATE INDEX idx_interface_configs_deleted_at ON interface_configs(deleted_at);

COMMENT ON TABLE interface_configs IS '接口配置表（接口类型模板下的具体接口列表）';
COMMENT ON COLUMN interface_configs.type_id IS '接口类型 ID';
COMMENT ON COLUMN interface_configs.name IS '接口名称（如拉取、查课、下单、查单、补刷、改密、暂停、提卷、余额）';
COMMENT ON COLUMN interface_configs.action IS '接口动作：pull/check/order/brush/change_password/pause/withdraw/balance';
COMMENT ON COLUMN interface_configs.method IS '请求方式：GET/POST';
COMMENT ON COLUMN interface_configs.path IS '接口路径（如 /api/xxx）';
COMMENT ON COLUMN interface_configs.request_params_schema IS '请求参数配置模板 JSON';
COMMENT ON COLUMN interface_configs.response_mapping IS '响应字段映射 JSON（上游字段→本地字段）';
COMMENT ON COLUMN interface_configs.is_enabled IS '是否启用';
COMMENT ON COLUMN interface_configs.sort IS '排序';
COMMENT ON COLUMN interface_configs.remark IS '备注';
```

### 4.16 供应商接口实例表 `supplier_interfaces`

```sql
CREATE TABLE supplier_interfaces (
    id BIGSERIAL PRIMARY KEY,
    supplier_id BIGINT NOT NULL,
    type_id BIGINT NOT NULL,
    auth_params JSONB,
    base_url VARCHAR(255),
    config_overrides JSONB,
    status SMALLINT NOT NULL DEFAULT 1,
    last_used_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    UNIQUE(supplier_id, type_id)
);

CREATE INDEX idx_supplier_interfaces_supplier_id ON supplier_interfaces(supplier_id);
CREATE INDEX idx_supplier_interfaces_type_id ON supplier_interfaces(type_id);
CREATE INDEX idx_supplier_interfaces_status ON supplier_interfaces(status);
CREATE INDEX idx_supplier_interfaces_deleted_at ON supplier_interfaces(deleted_at);

COMMENT ON TABLE supplier_interfaces IS '供应商接口实例表（供应商选择接口类型模板后，配置自己的认证参数和覆盖项）';
COMMENT ON COLUMN supplier_interfaces.supplier_id IS '供应商 ID';
COMMENT ON COLUMN supplier_interfaces.type_id IS '接口类型 ID';
COMMENT ON COLUMN supplier_interfaces.auth_params IS '认证参数 JSON（如 {"uid": "xxx", "key": "xxx"}）';
COMMENT ON COLUMN supplier_interfaces.base_url IS '接口地址（覆盖模板默认地址）';
COMMENT ON COLUMN supplier_interfaces.config_overrides IS '接口配置覆盖项 JSON（可覆盖模板的请求参数、响应映射）';
COMMENT ON COLUMN supplier_interfaces.status IS '状态：1=启用 0=禁用';
COMMENT ON COLUMN supplier_interfaces.last_used_at IS '最后使用时间';
```

### 4.17 接口管理系统 - JSONB 配置示例

#### 4.17.1 接口类型 - 认证参数配置模板

```json
// interface_types.auth_params_schema 示例（29 通用类型）
{
  "params": [
    {
      "key": "uid",
      "label": "UID",
      "placeholder": "请输入 UID",
      "required": true
    },
    {
      "key": "key",
      "label": "Key",
      "placeholder": "请输入 Key",
      "required": true
    }
  ]
}
```

#### 4.14.2 接口配置 - 请求参数配置模板

```json
// interface_configs.request_params_schema 示例（拉取商品接口）
{
  "params": [
    {
      "key": "page",
      "label": "页码",
      "type": "number",
      "default": 1,
      "required": false
    },
    {
      "key": "per_page",
      "label": "每页条数",
      "type": "number",
      "default": 100,
      "required": false
    }
  ]
}
```

#### 4.14.3 接口配置 - 响应字段映射

```json
// interface_configs.response_mapping 示例（拉取商品接口）
{
  "data_path": "data.list",
  "total_path": "data.count",
  "fields": {
    "id": "id",
    "name": "name",
    "price": "price",
    "content": "content",
    "category_id": "cid"
  }
}
```

**字段说明**：
- `data_path`：从响应中提取数据列表的路径（支持点语法）
- `total_path`：从响应中提取总数的路径
- `fields`：上游字段 → 本地字段的映射

#### 4.14.4 供应商接口实例 - 配置覆盖项

```json
// supplier_interfaces.config_overrides 示例
{
  "request_params": {
    "per_page": 50
  },
  "response_mapping": {
    "fields": {
      "name": "title"
    }
  }
}
```

**说明**：供应商可以在模板基础上覆盖部分配置，未覆盖的部分使用模板默认值。

### 4.18 接口管理系统 - 业务流程

#### 4.18.1 配置流程

```
1. 管理员创建接口类型（如 29 通用、ikun、Dick 等）
   - 配置认证参数模板（uid, key, token 等）

2. 管理员为该接口类型添加接口列表
   - 拉取接口：action=pull, path=/api/xxx
   - 下单接口：action=order, path=/api/xxx
   - 查单接口：action=check, path=/api/xxx
   - 补刷接口：action=brush, path=/api/xxx
   - 改密接口：action=change_password, path=/api/xxx
   - 暂停接口：action=pause, path=/api/xxx
   - 提卷接口：action=withdraw, path=/api/xxx
   - 余额接口：action=balance, path=/api/xxx
   - 每个接口配置：请求方式、请求参数、响应字段映射

3. 添加供应商时，选择接口类型
   - 填写认证参数（UID、Key 等）
   - 可覆盖模板默认配置

4. 系统调用上游接口时
   - 根据供应商选择的接口类型找到配置
   - 根据 action（pull/order/brush 等）找到具体接口配置
   - 使用认证参数 + 请求参数组装请求
   - 调用上游接口
   - 根据响应映射解析响应数据
```

#### 4.18.2 接口调用流程

```
1. 根据 supplier_id + type_id 找到供应商接口实例
2. 根据 action（如 pull/order/check）找到接口配置
3. 组装请求：
   - URL = base_url + path
   - 认证参数 = auth_params（uid, key 等）
   - 请求参数 = request_params + 业务参数
4. 发起 HTTP 请求（GET/POST）
5. 解析响应：
   - 根据 response_mapping.fields 映射字段
   - 根据 data_path 提取数据列表
6. 返回标准化数据
```

#### 4.18.3 预置接口类型

| 接口类型 | 说明 |
|---------|------|
| 29 通用 | 通用 29 协议接口 |
| ikun | ikun 平台接口 |
| Dick | Dick 平台接口 |
| 欲梦 | 欲梦平台接口 |
| 霍希 | 霍希平台接口 |
| 奶昔 | 奶昔平台接口 |
| 千 U | 千 U 平台接口 |
| YYY | YYY 平台接口 |
| UU | UU 平台接口 |
| 龙猫 | 龙猫平台接口 |
| 志强 | 志强平台接口 |
| KBD | KBD 平台接口 |
| Coco | Coco 平台接口 |
| 懒洋洋 | 懒洋洋平台接口 |
| 自定义 | 用户自定义接口类型 |

### 4.19 订单表 `orders`

```sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    supplier_id BIGINT NOT NULL DEFAULT 0,
    remote_order_no VARCHAR(100),
    platform_name VARCHAR(200) NOT NULL,
    school VARCHAR(100) NOT NULL,
    student_name VARCHAR(50) NOT NULL,
    account VARCHAR(100) NOT NULL,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    course_id VARCHAR(255) NOT NULL DEFAULT '',
    course_name VARCHAR(255),
    price DECIMAL(10, 2) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    dock_status SMALLINT NOT NULL DEFAULT 0,
    process VARCHAR(255),
    is_fast_brush BOOLEAN NOT NULL DEFAULT FALSE,
    retry_count INTEGER NOT NULL DEFAULT 0,
    remark VARCHAR(500),
    score VARCHAR(50),
    study_time VARCHAR(50),
    client_ip VARCHAR(50) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_product_id ON orders(product_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_dock_status ON orders(dock_status);
CREATE INDEX idx_orders_account ON orders(account);
CREATE INDEX idx_orders_created_at ON orders(created_at);
CREATE INDEX idx_orders_deleted_at ON orders(deleted_at);

COMMENT ON TABLE orders IS '订单表';
COMMENT ON COLUMN orders.user_id IS '用户 ID';
COMMENT ON COLUMN orders.product_id IS '商品 ID';
COMMENT ON COLUMN orders.supplier_id IS '货源 ID';
COMMENT ON COLUMN orders.remote_order_no IS '上游订单号';
COMMENT ON COLUMN orders.platform_name IS '平台名称';
COMMENT ON COLUMN orders.school IS '学校';
COMMENT ON COLUMN orders.student_name IS '姓名';
COMMENT ON COLUMN orders.account IS '账号';
COMMENT ON COLUMN orders.password IS '密码';
COMMENT ON COLUMN orders.phone IS '手机号';
COMMENT ON COLUMN orders.course_id IS '课程 ID';
COMMENT ON COLUMN orders.course_name IS '课程名称';
COMMENT ON COLUMN orders.price IS '扣费金额';
COMMENT ON COLUMN orders.status IS '状态：pending/success/failed/processing/cancelled';
COMMENT ON COLUMN orders.dock_status IS '对接状态：0=待处理 1=成功 2=失败 3=重复 4=取消 99=无需对接';
COMMENT ON COLUMN orders.process IS '进度';
COMMENT ON COLUMN orders.is_fast_brush IS '是否秒刷';
COMMENT ON COLUMN orders.retry_count IS '补刷次数';
COMMENT ON COLUMN orders.remark IS '备注';
COMMENT ON COLUMN orders.score IS '分数';
COMMENT ON COLUMN orders.study_time IS '学习时长';
COMMENT ON COLUMN orders.client_ip IS '下单 IP';
```

### 4.20 支付订单表 `pay_orders`

```sql
CREATE TABLE pay_orders (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    order_no VARCHAR(50) NOT NULL UNIQUE,
    trade_no VARCHAR(100),
    amount DECIMAL(10, 2) NOT NULL,
    currency_type VARCHAR(20) NOT NULL DEFAULT 'points',
    pay_type VARCHAR(20),
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    client_ip VARCHAR(50) NOT NULL,
    domain VARCHAR(100),
    paid_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_pay_orders_user_id ON pay_orders(user_id);
CREATE INDEX idx_pay_orders_status ON pay_orders(status);
CREATE INDEX idx_pay_orders_order_no ON pay_orders(order_no);
CREATE INDEX idx_pay_orders_deleted_at ON pay_orders(deleted_at);

COMMENT ON TABLE pay_orders IS '支付订单表';
COMMENT ON COLUMN pay_orders.user_id IS '用户 ID';
COMMENT ON COLUMN pay_orders.order_no IS '订单号';
COMMENT ON COLUMN pay_orders.trade_no IS '平台订单号';
COMMENT ON COLUMN pay_orders.amount IS '金额';
COMMENT ON COLUMN pay_orders.currency_type IS '货币类型：points=积分 coin=金币';
COMMENT ON COLUMN pay_orders.pay_type IS '支付方式：alipay/wxpay/qqpay';
COMMENT ON COLUMN pay_orders.status IS '状态：pending/paid/cancelled';
COMMENT ON COLUMN pay_orders.client_ip IS 'IP';
COMMENT ON COLUMN pay_orders.domain IS '域名';
COMMENT ON COLUMN pay_orders.paid_at IS '支付时间';
```

### 4.21 充值卡密表 `recharge_cards`

```sql
CREATE TABLE recharge_cards (
    id BIGSERIAL PRIMARY KEY,
    card_no VARCHAR(50) NOT NULL UNIQUE,
    amount DECIMAL(10, 2) NOT NULL,
    status SMALLINT NOT NULL DEFAULT 0,
    used_by BIGINT,
    used_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_recharge_cards_status ON recharge_cards(status);
CREATE INDEX idx_recharge_cards_card_no ON recharge_cards(card_no);
CREATE INDEX idx_recharge_cards_deleted_at ON recharge_cards(deleted_at);

COMMENT ON TABLE recharge_cards IS '充值卡密表';
COMMENT ON COLUMN recharge_cards.card_no IS '卡密';
COMMENT ON COLUMN recharge_cards.amount IS '面额';
COMMENT ON COLUMN recharge_cards.status IS '状态：0=未使用 1=已使用';
COMMENT ON COLUMN recharge_cards.used_by IS '使用者 ID';
COMMENT ON COLUMN recharge_cards.used_at IS '使用时间';
```

### 4.20 密价表 `secret_prices`

```sql
CREATE TABLE secret_prices (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    mode SMALLINT NOT NULL DEFAULT 2,
    price DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    source VARCHAR(20) NOT NULL DEFAULT 'manual',
    remark VARCHAR(255),
    created_by BIGINT,
    updated_by BIGINT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP,
    UNIQUE(user_id, product_id, source)
);

CREATE INDEX idx_secret_prices_product_id ON secret_prices(product_id);
CREATE INDEX idx_secret_prices_deleted_at ON secret_prices(deleted_at);

COMMENT ON TABLE secret_prices IS '用户商品密价表';
COMMENT ON COLUMN secret_prices.user_id IS '用户 ID';
COMMENT ON COLUMN secret_prices.product_id IS '商品 ID';
COMMENT ON COLUMN secret_prices.mode IS '计算模式：0=直接减价 1=先减后乘 2=固定价格';
COMMENT ON COLUMN secret_prices.price IS '密价金额';
COMMENT ON COLUMN secret_prices.source IS '密价来源：manual=手动 pledge=质押';
COMMENT ON COLUMN secret_prices.remark IS '备注';
```

### 4.21 质押配置表 `pledge_configs`

```sql
CREATE TABLE pledge_configs (
    id BIGSERIAL PRIMARY KEY,
    category_id BIGINT NOT NULL,
    category_name VARCHAR(100),
    amount DECIMAL(10, 2) NOT NULL,
    discount_rate DECIMAL(10, 2) NOT NULL,
    status SMALLINT NOT NULL DEFAULT 1,
    day_options JSONB,
    cancel_fee DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    type SMALLINT NOT NULL DEFAULT 1,
    remark VARCHAR(255),
    created_by BIGINT,
    updated_by BIGINT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_pledge_configs_category ON pledge_configs(category_id);
CREATE INDEX idx_pledge_configs_status ON pledge_configs(status);
CREATE INDEX idx_pledge_configs_deleted_at ON pledge_configs(deleted_at);

COMMENT ON TABLE pledge_configs IS '质押配置表';
COMMENT ON COLUMN pledge_configs.category_id IS '分类 ID';
COMMENT ON COLUMN pledge_configs.category_name IS '分类名称快照';
COMMENT ON COLUMN pledge_configs.amount IS '质押金额';
COMMENT ON COLUMN pledge_configs.discount_rate IS '折扣率';
COMMENT ON COLUMN pledge_configs.status IS '状态：1=生效 2=禁用';
COMMENT ON COLUMN pledge_configs.day_options IS '可选天数 (JSON 数组)';
COMMENT ON COLUMN pledge_configs.cancel_fee IS '提前取消扣费比例 (0-1)';
COMMENT ON COLUMN pledge_configs.type IS '质押类型：1=扣除余额 2=充值';
COMMENT ON COLUMN pledge_configs.remark IS '备注';
```

### 4.19 质押记录表 `pledge_records`

```sql
CREATE TABLE pledge_records (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    config_id BIGINT NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    pledge_days INTEGER NOT NULL,
    discount_rate DECIMAL(10, 2) NOT NULL,
    cancel_fee_amount DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    status SMALLINT NOT NULL DEFAULT 1,
    start_at TIMESTAMP NOT NULL,
    end_at TIMESTAMP,
    cancelled_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_pledge_records_user_id ON pledge_records(user_id);
CREATE INDEX idx_pledge_records_config_id ON pledge_records(config_id);
CREATE INDEX idx_pledge_records_status ON pledge_records(status);
CREATE INDEX idx_pledge_records_end_at ON pledge_records(end_at);
CREATE INDEX idx_pledge_records_deleted_at ON pledge_records(deleted_at);

COMMENT ON TABLE pledge_records IS '质押记录表';
COMMENT ON COLUMN pledge_records.user_id IS '用户 ID';
COMMENT ON COLUMN pledge_records.config_id IS '配置 ID';
COMMENT ON COLUMN pledge_records.amount IS '质押金额';
COMMENT ON COLUMN pledge_records.pledge_days IS '质押天数';
COMMENT ON COLUMN pledge_records.discount_rate IS '质押时折扣率';
COMMENT ON COLUMN pledge_records.cancel_fee_amount IS '取消扣费金额';
COMMENT ON COLUMN pledge_records.status IS '状态：1=有效 2=到期 3=取消';
COMMENT ON COLUMN pledge_records.start_at IS '开始时间';
COMMENT ON COLUMN pledge_records.end_at IS '结束时间';
COMMENT ON COLUMN pledge_records.cancelled_at IS '取消时间';
```

### 4.20 公告表 `announcements`

```sql
CREATE TABLE announcements (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    is_pinned BOOLEAN NOT NULL DEFAULT FALSE,
    status SMALLINT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_announcements_user_id ON announcements(user_id);
CREATE INDEX idx_announcements_status_is_pinned ON announcements(status, is_pinned);
CREATE INDEX idx_announcements_deleted_at ON announcements(deleted_at);

COMMENT ON TABLE announcements IS '公告表';
COMMENT ON COLUMN announcements.user_id IS '发布者 ID';
COMMENT ON COLUMN announcements.title IS '标题';
COMMENT ON COLUMN announcements.content IS '内容';
COMMENT ON COLUMN announcements.is_pinned IS '是否置顶';
COMMENT ON COLUMN announcements.status IS '状态';
```

### 4.21 工单分类表 `ticket_categories`

```sql
CREATE TABLE ticket_categories (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    icon VARCHAR(100),
    sort INTEGER NOT NULL DEFAULT 100,
    status SMALLINT NOT NULL DEFAULT 1,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_ticket_categories_status ON ticket_categories(status);
CREATE INDEX idx_ticket_categories_deleted_at ON ticket_categories(deleted_at);

COMMENT ON TABLE ticket_categories IS '工单分类表';
COMMENT ON COLUMN ticket_categories.name IS '分类名称';
COMMENT ON COLUMN ticket_categories.icon IS '图标';
COMMENT ON COLUMN ticket_categories.sort IS '排序';
COMMENT ON COLUMN ticket_categories.status IS '状态：1=启用 0=禁用';
```

### 4.22 工单主表 `tickets`

```sql
CREATE TABLE tickets (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    category_id BIGINT NOT NULL,
    order_id BIGINT,
    title VARCHAR(100) NOT NULL,
    content VARCHAR(2000) NOT NULL,
    priority SMALLINT NOT NULL DEFAULT 2,
    status SMALLINT NOT NULL DEFAULT 1,
    assigned_to BIGINT,
    reply_count INTEGER NOT NULL DEFAULT 0,
    last_reply_at TIMESTAMP,
    closed_at TIMESTAMP,
    closed_by BIGINT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_tickets_user_id ON tickets(user_id);
CREATE INDEX idx_tickets_category_id ON tickets(category_id);
CREATE INDEX idx_tickets_order_id ON tickets(order_id);
CREATE INDEX idx_tickets_status ON tickets(status);
CREATE INDEX idx_tickets_priority ON tickets(priority);
CREATE INDEX idx_tickets_assigned_to ON tickets(assigned_to);
CREATE INDEX idx_tickets_created_at ON tickets(created_at);
CREATE INDEX idx_tickets_deleted_at ON tickets(deleted_at);

COMMENT ON TABLE tickets IS '工单主表';
COMMENT ON COLUMN tickets.user_id IS '提交用户 ID';
COMMENT ON COLUMN tickets.category_id IS '工单分类 ID';
COMMENT ON COLUMN tickets.order_id IS '关联订单 ID（可选）';
COMMENT ON COLUMN tickets.title IS '工单标题';
COMMENT ON COLUMN tickets.content IS '问题描述';
COMMENT ON COLUMN tickets.priority IS '优先级：1=低 2=中 3=高 4=紧急';
COMMENT ON COLUMN tickets.status IS '状态：1=待处理 2=处理中 3=已解决 4=已关闭';
COMMENT ON COLUMN tickets.assigned_to IS '分配处理人 ID';
COMMENT ON COLUMN tickets.reply_count IS '回复次数';
COMMENT ON COLUMN tickets.last_reply_at IS '最后回复时间';
COMMENT ON COLUMN tickets.closed_at IS '关闭时间';
COMMENT ON COLUMN tickets.closed_by IS '关闭操作人 ID';
```

### 4.23 工单回复表 `ticket_replies`

```sql
CREATE TABLE ticket_replies (
    id BIGSERIAL PRIMARY KEY,
    ticket_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    content VARCHAR(5000) NOT NULL,
    is_admin BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_ticket_replies_ticket_id ON ticket_replies(ticket_id);
CREATE INDEX idx_ticket_replies_user_id ON ticket_replies(user_id);
CREATE INDEX idx_ticket_replies_created_at ON ticket_replies(created_at);
CREATE INDEX idx_ticket_replies_deleted_at ON ticket_replies(deleted_at);

COMMENT ON TABLE ticket_replies IS '工单回复表';
COMMENT ON COLUMN ticket_replies.ticket_id IS '工单 ID';
COMMENT ON COLUMN ticket_replies.user_id IS '回复用户 ID';
COMMENT ON COLUMN ticket_replies.content IS '回复内容';
COMMENT ON COLUMN ticket_replies.is_admin IS '是否管理员回复';
```

### 4.24 工单附件表 `ticket_attachments`

```sql
CREATE TABLE ticket_attachments (
    id BIGSERIAL PRIMARY KEY,
    ticket_id BIGINT NOT NULL,
    reply_id BIGINT,
    user_id BIGINT NOT NULL,
    file_url VARCHAR(500) NOT NULL,
    file_size INTEGER NOT NULL,
    mime_type VARCHAR(50),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_ticket_attachments_ticket_id ON ticket_attachments(ticket_id);
CREATE INDEX idx_ticket_attachments_reply_id ON ticket_attachments(reply_id);
CREATE INDEX idx_ticket_attachments_user_id ON ticket_attachments(user_id);
CREATE INDEX idx_ticket_attachments_deleted_at ON ticket_attachments(deleted_at);

COMMENT ON TABLE ticket_attachments IS '工单附件表';
COMMENT ON COLUMN ticket_attachments.ticket_id IS '工单 ID';
COMMENT ON COLUMN ticket_attachments.reply_id IS '回复 ID（为空表示工单主附件）';
COMMENT ON COLUMN ticket_attachments.user_id IS '上传用户 ID';
COMMENT ON COLUMN ticket_attachments.file_url IS '文件 URL';
COMMENT ON COLUMN ticket_attachments.file_size IS '文件大小 (字节)';
COMMENT ON COLUMN ticket_attachments.mime_type IS 'MIME 类型';
```

### 4.25 操作日志表 `operation_logs`

```sql
CREATE TABLE operation_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    action VARCHAR(50) NOT NULL,
    module VARCHAR(50) NOT NULL,
    description VARCHAR(500) NOT NULL,
    amount DECIMAL(10, 2) NOT NULL DEFAULT 0.00,
    balance_before DECIMAL(10, 2),
    balance_after DECIMAL(10, 2),
    related_id BIGINT,
    ip VARCHAR(50) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_operation_logs_user_id ON operation_logs(user_id);
CREATE INDEX idx_operation_logs_action ON operation_logs(action);
CREATE INDEX idx_operation_logs_created_at ON operation_logs(created_at);
CREATE INDEX idx_operation_logs_deleted_at ON operation_logs(deleted_at);

COMMENT ON TABLE operation_logs IS '操作日志表';
COMMENT ON COLUMN operation_logs.user_id IS '操作用户 ID';
COMMENT ON COLUMN operation_logs.action IS '操作类型：login/recharge/deduct/order/modify_rate/open_account/brush/stop 等';
COMMENT ON COLUMN operation_logs.module IS '操作模块';
COMMENT ON COLUMN operation_logs.description IS '操作描述';
COMMENT ON COLUMN operation_logs.amount IS '变动金额（可正可负）';
COMMENT ON COLUMN operation_logs.balance_before IS '变动前余额';
COMMENT ON COLUMN operation_logs.balance_after IS '变动后余额';
COMMENT ON COLUMN operation_logs.related_id IS '关联 ID（订单号/用户 ID 等）';
COMMENT ON COLUMN operation_logs.ip IS 'IP 地址';
```

### 4.26 推送日志表 `push_logs`

```sql
CREATE TABLE push_logs (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    type VARCHAR(50) NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    error_msg VARCHAR(500),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_push_logs_user_id ON push_logs(user_id);
CREATE INDEX idx_push_logs_type ON push_logs(type);
CREATE INDEX idx_push_logs_status ON push_logs(status);
CREATE INDEX idx_push_logs_created_at ON push_logs(created_at);
CREATE INDEX idx_push_logs_deleted_at ON push_logs(deleted_at);

COMMENT ON TABLE push_logs IS '推送日志表';
COMMENT ON COLUMN push_logs.user_id IS '用户 ID';
COMMENT ON COLUMN push_logs.type IS '推送类型';
COMMENT ON COLUMN push_logs.title IS '标题';
COMMENT ON COLUMN push_logs.content IS '内容';
COMMENT ON COLUMN push_logs.status IS '状态：pending/success/failed';
COMMENT ON COLUMN push_logs.error_msg IS '错误信息';
```

### 4.27 同步日志表 `sync_logs`

```sql
CREATE TABLE sync_logs (
    id BIGSERIAL PRIMARY KEY,
    supplier_id BIGINT NOT NULL,
    synced_count INTEGER NOT NULL DEFAULT 0,
    status VARCHAR(20) NOT NULL,
    error_msg VARCHAR(500),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_sync_logs_supplier_id ON sync_logs(supplier_id);
CREATE INDEX idx_sync_logs_created_at ON sync_logs(created_at);
CREATE INDEX idx_sync_logs_deleted_at ON sync_logs(deleted_at);

COMMENT ON TABLE sync_logs IS '同步日志表';
COMMENT ON COLUMN sync_logs.supplier_id IS '货源 ID';
COMMENT ON COLUMN sync_logs.synced_count IS '同步数量';
COMMENT ON COLUMN sync_logs.status IS '状态：success/failed';
COMMENT ON COLUMN sync_logs.error_msg IS '错误信息';
```

### 4.28 邮件日志表 `email_logs`

```sql
CREATE TABLE email_logs (
    id BIGSERIAL PRIMARY KEY,
    recipient VARCHAR(100) NOT NULL,
    scene VARCHAR(50) NOT NULL,
    code VARCHAR(10) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    error_msg VARCHAR(500),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_email_logs_recipient ON email_logs(recipient);
CREATE INDEX idx_email_logs_scene ON email_logs(scene);
CREATE INDEX idx_email_logs_created_at ON email_logs(created_at);
CREATE INDEX idx_email_logs_deleted_at ON email_logs(deleted_at);

COMMENT ON TABLE email_logs IS '邮件日志表';
COMMENT ON COLUMN email_logs.recipient IS '收件人';
COMMENT ON COLUMN email_logs.scene IS '场景：register/login/reset';
COMMENT ON COLUMN email_logs.code IS '验证码';
COMMENT ON COLUMN email_logs.status IS '状态：pending/success/failed';
COMMENT ON COLUMN email_logs.error_msg IS '错误信息';
```

### 4.29 系统配置表 `configs`

```sql
CREATE TABLE configs (
    id BIGSERIAL PRIMARY KEY,
    config_key VARCHAR(100) NOT NULL UNIQUE,
    config_value TEXT,
    description VARCHAR(200),
    group_name VARCHAR(50),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_configs_group_name ON configs(group_name);
CREATE INDEX idx_configs_config_key ON configs(config_key);
CREATE INDEX idx_configs_deleted_at ON configs(deleted_at);

COMMENT ON TABLE configs IS '系统配置表';
COMMENT ON COLUMN configs.config_key IS '配置键';
COMMENT ON COLUMN configs.config_value IS '配置值';
COMMENT ON COLUMN configs.description IS '说明';
COMMENT ON COLUMN configs.group_name IS '分组';
```

### 4.30 附件表 `attachments`

```sql
CREATE TABLE attachments (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL,
    name VARCHAR(255) NOT NULL,
    path VARCHAR(500) NOT NULL,
    url VARCHAR(500) NOT NULL,
    size INTEGER NOT NULL DEFAULT 0,
    mime_type VARCHAR(100),
    extension VARCHAR(20),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_attachments_user_id ON attachments(user_id);
CREATE INDEX idx_attachments_deleted_at ON attachments(deleted_at);

COMMENT ON TABLE attachments IS '附件表';
COMMENT ON COLUMN attachments.user_id IS '上传用户 ID';
COMMENT ON COLUMN attachments.name IS '原始文件名';
COMMENT ON COLUMN attachments.path IS '存储路径';
COMMENT ON COLUMN attachments.url IS '访问 URL';
COMMENT ON COLUMN attachments.size IS '文件大小 (字节)';
COMMENT ON COLUMN attachments.mime_type IS 'MIME 类型';
COMMENT ON COLUMN attachments.extension IS '扩展名';
```

### 4.31 定时任务表 `cron_jobs`

```sql
CREATE TABLE cron_jobs (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    command VARCHAR(500) NOT NULL,
    expression VARCHAR(100) NOT NULL,
    params JSONB,
    status SMALLINT NOT NULL DEFAULT 1,
    last_run_at TIMESTAMP,
    last_result VARCHAR(20),
    next_run_at TIMESTAMP,
    remark VARCHAR(500),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_cron_jobs_status ON cron_jobs(status);
CREATE INDEX idx_cron_jobs_deleted_at ON cron_jobs(deleted_at);

COMMENT ON TABLE cron_jobs IS '定时任务表';
COMMENT ON COLUMN cron_jobs.name IS '任务名称';
COMMENT ON COLUMN cron_jobs.command IS '执行命令';
COMMENT ON COLUMN cron_jobs.expression IS 'Cron 表达式';
COMMENT ON COLUMN cron_jobs.params IS '参数';
COMMENT ON COLUMN cron_jobs.status IS '状态';
COMMENT ON COLUMN cron_jobs.last_run_at IS '最后执行时间';
COMMENT ON COLUMN cron_jobs.last_result IS '最后结果';
COMMENT ON COLUMN cron_jobs.next_run_at IS '下次执行时间';
COMMENT ON COLUMN cron_jobs.remark IS '备注';
```

### 4.32 定时任务日志表 `cron_job_logs`

```sql
CREATE TABLE cron_job_logs (
    id BIGSERIAL PRIMARY KEY,
    job_id BIGINT NOT NULL,
    status VARCHAR(20) NOT NULL,
    output TEXT,
    error_msg VARCHAR(500),
    duration INTEGER,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_cron_job_logs_job_id ON cron_job_logs(job_id);
CREATE INDEX idx_cron_job_logs_status ON cron_job_logs(status);
CREATE INDEX idx_cron_job_logs_created_at ON cron_job_logs(created_at);

COMMENT ON TABLE cron_job_logs IS '定时任务日志表';
COMMENT ON COLUMN cron_job_logs.job_id IS '任务 ID';
COMMENT ON COLUMN cron_job_logs.status IS '执行状态：success/failed';
COMMENT ON COLUMN cron_job_logs.output IS '输出内容';
COMMENT ON COLUMN cron_job_logs.error_msg IS '错误信息';
COMMENT ON COLUMN cron_job_logs.duration IS '执行时长 (秒)';
```

### 4.33 商品变更日志表 `product_change_logs`

```sql
CREATE TABLE product_change_logs (
    id BIGSERIAL PRIMARY KEY,
    supplier_id BIGINT NOT NULL,
    action VARCHAR(20) NOT NULL,
    product_id BIGINT,
    product_name VARCHAR(255),
    old_price DECIMAL(10, 2),
    new_price DECIMAL(10, 2),
    old_status SMALLINT,
    new_status SMALLINT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_product_change_logs_supplier_id ON product_change_logs(supplier_id);
CREATE INDEX idx_product_change_logs_action ON product_change_logs(action);
CREATE INDEX idx_product_change_logs_created_at ON product_change_logs(created_at);
CREATE INDEX idx_product_change_logs_deleted_at ON product_change_logs(deleted_at);

COMMENT ON TABLE product_change_logs IS '商品变更日志表';
COMMENT ON COLUMN product_change_logs.supplier_id IS '货源 ID';
COMMENT ON COLUMN product_change_logs.action IS '操作：added/updated/deleted';
COMMENT ON COLUMN product_change_logs.product_id IS '商品 ID';
COMMENT ON COLUMN product_change_logs.product_name IS '商品名称';
COMMENT ON COLUMN product_change_logs.old_price IS '旧价格';
COMMENT ON COLUMN product_change_logs.new_price IS '新价格';
COMMENT ON COLUMN product_change_logs.old_status IS '旧状态';
COMMENT ON COLUMN product_change_logs.new_status IS '新状态';
```

### 4.31 自动管理配置表 `auto_rules`

```sql
CREATE TABLE auto_rules (
    id BIGSERIAL PRIMARY KEY,
    auto_ban_enabled BOOLEAN NOT NULL DEFAULT TRUE,
    auto_delete_enabled BOOLEAN NOT NULL DEFAULT TRUE,
    auto_unban_enabled BOOLEAN NOT NULL DEFAULT FALSE,
    ban_hours INTEGER NOT NULL DEFAULT 24,
    delete_hours INTEGER NOT NULL DEFAULT 72,
    balance_threshold DECIMAL(10, 2) NOT NULL DEFAULT 1.00,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_auto_rules_deleted_at ON auto_rules(deleted_at);

COMMENT ON TABLE auto_rules IS '自动管理配置表';
COMMENT ON COLUMN auto_rules.auto_ban_enabled IS '自动封禁';
COMMENT ON COLUMN auto_rules.auto_delete_enabled IS '自动删除';
COMMENT ON COLUMN auto_rules.auto_unban_enabled IS '自动解封';
COMMENT ON COLUMN auto_rules.ban_hours IS '封禁时长';
COMMENT ON COLUMN auto_rules.delete_hours IS '删除时长';
COMMENT ON COLUMN auto_rules.balance_threshold IS '余额阈值';
```

---

## 5. API 接口清单

### 5.1 认证模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/api/auth/login` | 公开 | 登录 |
| POST | `/api/auth/register` | 公开 | 注册 |
| POST | `/api/auth/reset` | 公开 | 重置密码 |
| POST | `/api/auth/send-code` | 公开 | 发送验证码 |
| POST | `/api/auth/logout` | 登录 | 退出登录 |

### 5.2 用户模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/users` | user.view | 用户列表 |
| GET | `/api/users/{id}` | user.view | 用户详情 |
| POST | `/api/users` | user.create | 添加用户 |
| PUT | `/api/users/{id}` | user.update | 编辑用户 |
| DELETE | `/api/users/{id}` | user.delete | 删除用户 |
| POST | `/api/users/{id}/ban` | user.ban | 封禁用户 |
| POST | `/api/users/{id}/recharge` | user.recharge | 充值 |
| GET | `/api/user/profile` | 登录 | 个人信息 |
| PUT | `/api/user/profile` | 登录 | 修改信息 |
| PUT | `/api/user/password` | 登录 | 修改密码 |

### 5.3 角色模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/roles` | admin | 角色列表 |
| GET | `/api/roles/{id}` | admin | 角色详情 |
| POST | `/api/roles` | admin | 添加角色 |
| PUT | `/api/roles/{id}` | admin | 编辑角色 |
| DELETE | `/api/roles/{id}` | admin | 删除角色 |
| POST | `/api/roles/{id}/permissions` | admin | 分配权限 |

### 5.4 权限模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/permissions` | admin | 权限列表 |
| GET | `/api/permissions/tree` | admin | 权限树 |
| POST | `/api/permissions` | admin | 添加权限 |
| PUT | `/api/permissions/{id}` | admin | 编辑权限 |
| DELETE | `/api/permissions/{id}` | admin | 删除权限 |

### 5.5 菜单模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/menus` | admin | 菜单列表 |
| GET | `/api/menus/tree` | admin | 菜单树 |
| GET | `/api/menus/user` | 登录 | 用户菜单 |
| POST | `/api/menus` | admin | 添加菜单 |
| PUT | `/api/menus/{id}` | admin | 编辑菜单 |
| DELETE | `/api/menus/{id}` | admin | 删除菜单 |

### 5.6 字典模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/dict/types` | admin | 字典类型列表 |
| POST | `/api/dict/types` | admin | 添加字典类型 |
| PUT | `/api/dict/types/{id}` | admin | 编辑字典类型 |
| DELETE | `/api/dict/types/{id}` | admin | 删除字典类型 |
| GET | `/api/dict/data` | admin | 字典数据列表 |
| POST | `/api/dict/data` | admin | 添加字典数据 |
| PUT | `/api/dict/data/{id}` | admin | 编辑字典数据 |
| DELETE | `/api/dict/data/{id}` | admin | 删除字典数据 |
| GET | `/api/dict/data/type/{type}` | 登录 | 按类型获取字典 |

### 5.7 等级模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/grades` | 登录 | 等级列表 |
| POST | `/api/grades` | admin | 添加等级 |
| PUT | `/api/grades/{id}` | admin | 编辑等级 |
| DELETE | `/api/grades/{id}` | admin | 删除等级 |

### 5.8 商品模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/products` | 登录 | 商品列表 |
| GET | `/api/products/{id}` | 登录 | 商品详情 |
| POST | `/api/products` | product.create | 添加商品 |
| PUT | `/api/products/{id}` | product.update | 编辑商品 |
| DELETE | `/api/products/{id}` | product.delete | 删除商品 |
| POST | `/api/products/{id}/sync` | product.sync | 同步商品 |

### 5.9 订单模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/orders` | 登录 | 订单列表 |
| GET | `/api/orders/{id}` | 登录 | 订单详情 |
| POST | `/api/orders` | 登录 | 创建订单 |
| PUT | `/api/orders/{id}` | order.update | 编辑订单 |
| POST | `/api/orders/{id}/refund` | order.refund | 退款 |
| DELETE | `/api/orders/{id}` | order.delete | 删除订单 |
| POST | `/api/orders/{id}/brush` | 登录 | 补刷 |
| POST | `/api/orders/{id}/stop` | 登录 | 停止 |
| POST | `/api/orders/{id}/cancel` | 登录 | 取消 |
| POST | `/api/orders/batch/brush` | 登录 | 批量补刷 |
| POST | `/api/orders/batch/stop` | 登录 | 批量停止 |

### 5.10 货源模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/suppliers` | admin | 货源列表 |
| GET | `/api/suppliers/{id}` | admin | 货源详情 |
| POST | `/api/suppliers` | admin | 添加货源 |
| PUT | `/api/suppliers/{id}` | admin | 编辑货源 |
| DELETE | `/api/suppliers/{id}` | admin | 删除货源 |
| POST | `/api/suppliers/{id}/sync` | admin | 同步货源 |

### 5.11 接口管理模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/interface/types` | admin | 接口类型列表 |
| POST | `/api/interface/types` | admin | 添加接口类型 |
| PUT | `/api/interface/types/{id}` | admin | 编辑接口类型 |
| DELETE | `/api/interface/types/{id}` | admin | 删除接口类型 |
| GET | `/api/interface/configs` | admin | 接口配置列表 |
| POST | `/api/interface/configs` | admin | 添加接口配置 |
| PUT | `/api/interface/configs/{id}` | admin | 编辑接口配置 |
| DELETE | `/api/interface/configs/{id}` | admin | 删除接口配置 |
| GET | `/api/suppliers/{id}/interfaces` | admin | 供应商接口实例列表 |
| POST | `/api/suppliers/{id}/interfaces` | admin | 添加供应商接口实例 |
| PUT | `/api/suppliers/{id}/interfaces/{interface_id}` | admin | 编辑供应商接口实例 |
| DELETE | `/api/suppliers/{id}/interfaces/{interface_id}` | admin | 删除供应商接口实例 |
| POST | `/api/suppliers/{id}/interfaces/{interface_id}/test` | admin | 测试接口连通性 |

### 5.12 充值卡密

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/cards` | admin | 卡密列表 |
| POST | `/api/cards/generate` | admin | 生成卡密 |
| POST | `/api/cards/use` | 登录 | 使用卡密 |

### 5.12 质押模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/pledge/configs` | 登录 | 质押配置列表 |
| POST | `/api/pledge/configs` | admin | 添加配置 |
| PUT | `/api/pledge/configs/{id}` | admin | 编辑配置 |
| DELETE | `/api/pledge/configs/{id}` | admin | 删除配置 |
| POST | `/api/pledge` | 登录 | 质押 |
| GET | `/api/pledge/records` | 登录 | 质押记录 |
| POST | `/api/pledge/{id}/renew` | 登录 | 续期 |
| POST | `/api/pledge/{id}/cancel` | 登录 | 解押 |

### 5.13 公告模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/announcements` | 登录 | 公告列表 |
| POST | `/api/announcements` | 登录 | 发布公告 |
| PUT | `/api/announcements/{id}` | 登录 | 编辑公告 |
| DELETE | `/api/announcements/{id}` | 登录 | 删除公告 |
| POST | `/api/announcements/{id}/read` | 登录 | 标记已读 |

### 5.14 工单模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/tickets` | 登录 | 工单列表 |
| GET | `/api/tickets/{id}` | 登录 | 工单详情（含回复列表） |
| POST | `/api/tickets` | 登录 | 提交工单 |
| POST | `/api/tickets/{id}/reply` | 登录 | 回复工单 |
| PUT | `/api/tickets/{id}` | admin | 编辑工单 |
| POST | `/api/tickets/{id}/assign` | admin | 分配工单 |
| POST | `/api/tickets/{id}/close` | admin | 关闭工单 |
| DELETE | `/api/tickets/{id}` | 登录 | 删除工单 |
| POST | `/api/tickets/{id}/attachments` | 登录 | 上传工单附件 |
| DELETE | `/api/tickets/attachments/{id}` | 登录 | 删除附件 |
| GET | `/api/ticket/categories` | 登录 | 工单分类列表 |
| POST | `/api/ticket/categories` | admin | 添加分类 |
| PUT | `/api/ticket/categories/{id}` | admin | 编辑分类 |
| DELETE | `/api/ticket/categories/{id}` | admin | 删除分类 |

### 5.15 代理模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/agent/subordinates` | 登录 | 下级列表 |
| POST | `/api/agent/recharge` | 登录 | 代理充值 |
| POST | `/api/agent/deduct` | 登录 | 扣除余额 |
| PUT | `/api/agent/rate` | 登录 | 修改费率 |
| POST | `/api/agent/reset-password` | 登录 | 重置密码 |
| POST | `/api/agent/invite-code` | 登录 | 设置邀请码 |
| POST | `/api/agent/migrate` | 登录 | 上级迁移 |

### 5.16 附件模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| POST | `/api/attachments/upload` | 登录 | 上传文件 |
| GET | `/api/attachments` | admin | 附件列表 |
| DELETE | `/api/attachments/{id}` | admin | 删除附件 |
| GET | `/api/attachments/download/{id}` | 登录 | 下载附件 |

### 5.17 系统配置

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/configs` | admin | 配置列表 |
| GET | `/api/configs/group/{group}` | admin | 分组配置 |
| PUT | `/api/configs` | admin | 更新配置 |

### 5.18 服务监控

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/monitor/server` | admin | 服务器信息 |
| GET | `/api/monitor/php` | admin | PHP 环境信息 |
| GET | `/api/monitor/database` | admin | 数据库信息 |
| GET | `/api/monitor/redis` | admin | Redis 信息 |
| GET | `/api/monitor/queue` | admin | 队列信息 |

### 5.19 数据表维护

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/database/tables` | admin | 数据表列表 |
| GET | `/api/database/tables/{name}` | admin | 表详情 |
| POST | `/api/database/tables/{name}/optimize` | admin | 优化表 |
| POST | `/api/database/tables/{name}/repair` | admin | 修复表 |
| POST | `/api/database/tables/{name}/truncate` | admin | 清空表 |

### 5.20 定时任务

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/cron/jobs` | admin | 任务列表 |
| POST | `/api/cron/jobs` | admin | 添加任务 |
| PUT | `/api/cron/jobs/{id}` | admin | 编辑任务 |
| DELETE | `/api/cron/jobs/{id}` | admin | 删除任务 |
| POST | `/api/cron/jobs/{id}/run` | admin | 手动执行 |
| GET | `/api/cron/jobs/{id}/logs` | admin | 执行日志 |

### 5.21 日志模块

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/logs/operations` | 登录 | 操作日志 |
| GET | `/api/logs/pushes` | 登录 | 推送日志 |
| GET | `/api/logs/syncs` | admin | 同步日志 |
| GET | `/api/logs/emails` | admin | 邮件日志 |

### 5.22 推送设置

| 方法 | 路径 | 权限 | 说明 |
|------|------|------|------|
| GET | `/api/push/settings` | 登录 | 获取通知设置 |
| PUT | `/api/push/settings` | 登录 | 保存通知设置 |
| POST | `/api/push/token` | 登录 | 保存推送 Token |
| POST | `/api/push/test` | 登录 | 测试推送 |
| POST | `/api/push/subscribe` | 登录 | 订阅推送（开启通知） |
| POST | `/api/push/unsubscribe` | 登录 | 取消订阅推送 |

#### 5.22.1 用户自行开通推送通知

**业务流程**：
1. 用户访问个人主页 `/profile` 或推送设置页面
2. 点击"开启通知"按钮
3. 浏览器弹出通知授权请求
4. 用户授权后，前端获取推送 Token（FCM/Web Push）
5. 调用 `POST /api/push/token` 保存 Token
6. 调用 `PUT /api/push/settings` 保存通知偏好设置

**通知设置 JSON 结构**：
```json
{
  "enable_order_notify": true,
  "enable_balance_notify": true,
  "enable_ticket_notify": true,
  "enable_announcement_notify": true,
  "enable_sync_notify": false
}
```

**字段说明**：
- `enable_order_notify`：订单通知（下单成功/失败/进度更新）
- `enable_balance_notify`：余额通知（充值成功/扣款通知）
- `enable_ticket_notify`：工单通知（新回复/状态变更）
- `enable_announcement_notify`：公告通知
- `enable_sync_notify`：同步通知（商品同步完成）

---

## 6. 系统管理模块

### 6.1 用户管理
- 用户基本信息维护（昵称、邮箱、头像等）
- 用户列表查询（分页、筛选、搜索）
- 添加/编辑/删除用户
- 封禁/解封用户
- 充值/扣款
- 重置密码
- 查看用户详情
- 分配角色

### 6.2 角色管理
- 角色 CRUD
- 用户可分配多个角色（多对多关系）
- 角色权限分配（树形选择）
- 角色越权保护（不能修改 super_admin 角色）
- 角色状态管理（启用/禁用）

### 6.3 菜单管理
- 菜单 CRUD（支持树形结构）
- 菜单类型：menu（菜单）、button（按钮）、link（外链）
- 菜单权限绑定
- 菜单图标、路径、组件配置
- 菜单排序
- 菜单可见性控制

### 6.4 字典管理
- 字典类型 CRUD
- 字典数据 CRUD
- 按类型获取字典数据
- 字典数据排序
- 状态管理（启用/禁用）

### 6.5 系统配置
- 配置项 CRUD
- 按分组管理配置
- 配置缓存（Redis）
- 配置导入/导出

### 6.6 服务监控
- 服务器信息：CPU、内存、磁盘、网络
- PHP 环境：版本、扩展、内存限制、上传限制
- 数据库信息：版本、连接数、数据库大小、表数量
- Redis 信息：版本、内存使用、连接数、命中率
- 队列信息：队列长度、处理速度、失败数量

### 6.7 附件管理
- 附件列表（分页、筛选）
- 附件预览
- 附件下载
- 附件删除（软删除）
- 附件统计

### 6.8 数据表维护
- 数据表列表（表名、记录数、大小、引擎）
- 表详情（字段、索引、结构）
- 优化表
- 修复表
- 清空表

### 6.9 定时任务
- 任务 CRUD
- Cron 表达式配置
- 任务状态管理（启用/禁用）
- 手动执行任务
- 执行日志查看
- 执行结果记录

**预置任务**：

| 任务名称 | Cron 表达式 | 说明 |
|---------|-----------|------|
| 货源同步 | `*/5 * * * *` | 每 5 分钟同步货源商品 |
| 自动管理 | `0 * * * *` | 每小时执行自动封禁/删除/解封 |
| 过期质押清理 | `0 2 * * *` | 每天凌晨 2 点处理到期质押 |
| 每日通知 | `0 9 * * *` | 每天 9 点发送每日数据通知 |
| 日志清理 | `0 3 * * 0` | 每周日 3 点清理 90 天前日志 |

---

## 7. 核心业务流程

### 7.1 用户注册

```
1. 接收参数：nickname, email, password, code, invite_code
2. 验证邮箱格式
3. 验证邮箱验证码 (Redis: email_code:register:{email}, TTL=5min)
4. 验证邀请码
5. 创建用户:
   - parent_id = 邀请人 ID
   - rate = 邀请人的 reward_amount
   - password = bcrypt 加密
6. 记录日志
7. 返回成功
```

### 7.2 用户登录

```
1. 接收参数：email, password
2. 验证账号密码
3. 检查状态
4. 生成 JWT Token
5. 更新登录信息
6. 记录日志
7. 返回 Token 和用户信息
```

### 7.3 商品价格计算

```
Step 1: 获取基础价格 price
Step 2: 应用代理费率
  if calc_operator == '*' → price = price × user.rate
  if calc_operator == '+' → price = price + user.rate
Step 3: 检查质押折扣
  if 有质押 → 应用折扣
Step 4: 检查密价
  if 有密价 → 应用密价
Step 5: 返回价格
```

### 7.4 订单创建

```
1. 接收参数：product_id, school, student_name, account, password, phone, course_id
2. 查询商品信息
3. 计算价格
4. 检查余额
5. 开启事务
6. 扣除余额
7. 创建订单
8. 记录日志
9. 推送到队列异步处理
10. 提交事务
11. 返回成功
```

### 7.5 代理开户

```
1. 接收参数：nickname, email, password, rate
2. 验证账号格式、昵称唯一性
3. 验证费率合法性 (不能比自己低、0.2-0.8 范围)
4. 根据费率查找对应等级
5. 计算扣费：initial_recharge × (上级费率 / 下级费率) + open_fee
6. 确认提示 (展示扣费明细)
7. 检查上级余额
8. 创建用户:
   - parent_id = 上级 ID
   - rate = 设置的费率
9. 扣除上级开户手续费
10. 给新用户充值 initial_recharge
11. 记录操作日志
12. 返回成功
```

### 7.6 代理充值

```
1. 接收参数：user_id, amount
2. 验证：是自己的下级
3. 计算扣费：amount × (上级费率 / 下级费率)
4. 检查上级余额
5. 扣除上级余额
6. 增加下级余额 (同时增加 total_recharge)
7. 记录操作日志
8. 返回成功
```

### 7.7 修改费率

```
1. 接收参数：user_id, new_rate
2. 验证：是直属下级
3. 验证：新费率不能低于自己的费率
4. 查询等级表获取 modify_fee
5. 计算新余额：原余额 / 原费率 × 新费率
6. 开启事务
7. 扣除改价费 (modify_fee)
8. 更新下级费率
9. 更新下级余额
10. 记录日志
11. 提交事务
12. 返回成功
```

### 7.8 上级迁移

```
1. 接收参数：new_parent_id (新上级 ID)
2. 验证：新上级不能是自己
3. 验证：新上级不能是自己的下级
4. 验证：新上级费率不能比自己低 (防止恶意迁移到低价区)
5. 更新 parent_id
6. 余额不变
7. 费率不变
8. 记录日志
9. 返回成功
```

### 7.9 提交工单

```
1. 接收参数：category_id, order_id(可选), title, content, priority, attachments
2. 验证工单分类
3. 如果有关联订单：
   - 验证订单归属（必须是自己或自己下级的订单）
   - 验证订单存在且未被删除
4. 验证附件：
   - 图片类型限制（jpg/png/gif/webp）
   - 单张≤5MB
   - 最多 5 张
5. 创建工单：
   - status = 1 (待处理)
   - reply_count = 0
6. 上传附件（如有）：
   - 关联 ticket_id
   - reply_id = null（主工单附件）
7. 返回工单 ID
```

### 7.10 回复工单

```
1. 接收参数：ticket_id, content, attachments
2. 验证工单存在且状态不是"已关闭"
3. 验证权限：
   - 用户回复：必须是工单提交者
   - 管理员回复：检查权限
4. 创建回复记录：
   - user_id = 当前用户 ID
   - is_admin = 当前角色判断
5. 上传附件（如有）：
   - 关联 ticket_id
   - reply_id = 新创建的回复 ID
6. 更新工单：
   - reply_count += 1
   - last_reply_at = 当前时间
   - 如果是管理员首次回复：status = 2 (处理中)
7. 推送通知（如果用户开启了推送）
8. 返回成功
```

### 7.11 关闭工单

```
1. 接收参数：ticket_id
2. 验证工单存在
3. 验证权限（管理员或工单提交者）
4. 更新工单：
   - status = 4 (已关闭)
   - closed_at = 当前时间
   - closed_by = 当前用户 ID
5. 记录日志
6. 推送通知
7. 返回成功
```

---

## 8. 价格计算规则

### 8.1 优先级

```
密价 > 质押折扣 > 代理费率 > 基础价格
```

### 8.2 详细计算

```
1. 基础价格 = product.price
2. 代理价格 = 基础价格 × 或 + user.rate (根据 calc_operator)
3. 质押价格 = 代理价格 × 或 - 质押折扣
4. 密价 = 最终价格
```

### 8.3 代理体系价格差异

```
上游价格：10 元
管理员：rate = 1.0 → 用户看到 10 元

一级代理 A: rate = 0.6 → 成本 6 元
  设置下级 B: rate = 0.7 → B 的成本 7 元
  B 的下单价格 = 10 × 0.7 = 7 元
  A 赚取差价通过充值扣费实现
```

---

## 9. 系统配置

### 9.1 配置清单

| 分组 | 配置键 | 说明 | 类型 | 默认值 |
|------|--------|------|------|--------|
| site | site_name | 网站名称 | string | - |
| site | keywords | 关键词 | string | - |
| site | description | 描述 | string | - |
| site | logo | Logo | string | - |
| site | scroll_notice | 滚动公告 | string | - |
| feature | parent_login | 上级登录 | boolean | - |
| feature | parent_migrate | 上级迁移 | boolean | - |
| feature | watermark | 水印 | boolean | - |
| feature | category | 分类 | boolean | - |
| pay | epay_api | 易支付 API | string | - |
| pay | epay_pid | 商户 ID | string | - |
| pay | epay_key | 商户密钥 | string | - |
| pay | alipay | 支付宝 | boolean | - |
| pay | wxpay | 微信 | boolean | - |
| pay | qqpay | QQ 支付 | boolean | - |
| pay | min_recharge | 最低充值 | int | - |
| user | user_open | 开户开关 | boolean | - |
| user | open_fee | 开户费 | int | - |
| user | invite_register | 邀请注册 | boolean | - |
| user | cross_min_amount | 跨户最低金额 | int | 20 |
| auto | auto_ban | 自动封禁 | boolean | true |
| auto | auto_delete | 自动删除 | boolean | true |
| auto | auto_unban | 自动解封 | boolean | false |
| auto | ban_hours | 封禁时长 | int | 24 |
| auto | delete_hours | 删除时长 | int | 72 |
| auto | balance_threshold | 余额阈值 | float | 1 |
| mail | smtp_host | SMTP 服务器 | string | - |
| mail | smtp_port | SMTP 端口 | int | 465 |
| mail | smtp_secure | 加密方式 | string | ssl |
| mail | smtp_user | SMTP 用户名 | string | - |
| mail | smtp_pass | SMTP 密码 | string | - |
| mail | smtp_from | 发件人 | string | - |
| activity | recharge_switch | 充值活动 | boolean | - |
| activity | recharge_days | 活动日期 | string | - |
| activity | recharge_rate | 活动倍率 | string | - |
| activity | recharge_min | 最低金额 | int | - |

---

## 10. 技术架构

### 10.1 技术栈

| 层级 | 技术 |
|------|------|
| 框架 | Webman |
| ORM | ThinkORM |
| 缓存 | Redis |
| 队列 | Redis Queue |
| 数据库 | PostgreSQL 12+ |
| 认证 | JWT |
| 前端 | Vue 3 + Element Plus |

### 10.2 目录结构

```
webman-app/
├── app/
│   ├── controller/
│   │   ├── AuthController.php
│   │   ├── UserController.php
│   │   ├── RoleController.php
│   │   ├── PermissionController.php
│   │   ├── MenuController.php
│   │   ├── DictController.php
│   │   ├── GradeController.php
│   │   ├── ProductController.php
│   │   ├── OrderController.php
│   │   ├── SupplierController.php
│   │   ├── CardController.php
│   │   ├── PledgeController.php
│   │   ├── AnnouncementController.php
│   │   ├── TicketController.php
│   │   ├── AgentController.php
│   │   ├── AttachmentController.php
│   │   ├── ConfigController.php
│   │   ├── MonitorController.php
│   │   ├── DatabaseController.php
│   │   ├── CronController.php
│   │   ├── LogController.php
│   │   └── PushController.php
│   ├── logic/              # 业务逻辑层 (参照 SaiAdmin)
│   │   ├── UserLogic.php
│   │   ├── OrderLogic.php
│   │   ├── ProductLogic.php
│   │   └── ...
│   ├── model/              # 数据模型
│   │   ├── User.php
│   │   ├── Order.php
│   │   ├── Product.php
│   │   └── ...
│   ├── validate/           # 验证器
│   │   ├── UserValidate.php
│   │   ├── OrderValidate.php
│   │   └── ...
│   ├── service/            # 服务层 (复杂业务逻辑)
│   │   ├── PriceCalculator.php
│   │   ├── SyncService.php
│   │   ├── PayService.php
│   │   ├── PushService.php
│   │   ├── EmailService.php
│   │   └── UpstreamClient.php
│   ├── middleware/
│   │   ├── AuthMiddleware.php
│   │   ├── PermissionMiddleware.php
│   │   └── LogMiddleware.php
│   ├── job/                # 队列任务
│   │   ├── ProcessOrderJob.php
│   │   ├── SyncSupplierJob.php
│   │   ├── PushNotificationJob.php
│   │   ├── EmailSendJob.php
│   │   └── BatchOperationJob.php
│   └── exception/
├── config/
│   ├── app.php
│   ├── database.php
│   ├── redis.php
│   ├── queue.php
│   ├── route.php
│   ├── middleware.php
│   └── process.php
├── process/
│   └── SyncProcess.php
└── public/
```

### 10.3 Redis 使用

| 用途 | Key | TTL |
|------|-----|-----|
| 邮箱验证码 | `email_code:register:{email}` | 5min |
| 公告已读 | `announcement_read:{user_id}` (Set) | 永久 |
| 商品缓存 | `products:{user_id}:{hash}` | 60s |
| JWT 黑名单 | `jwt_blacklist:{jti}` | Token 有效期 |
| 配置缓存 | `config:{key}` | 永久 |
| 字典缓存 | `dict:{type}` | 永久 |

### 10.4 队列使用

| 队列 | 用途 | 消费者数 |
|------|------|---------|
| `order_process` | 订单异步处理 | 3 |
| `supplier_sync` | 货源商品同步 | 1 |
| `push_notification` | 推送通知发送 | 2 |
| `email_send` | 邮件发送 | 1 |
| `batch_operations` | 批量订单操作 | 2 |

### 10.5 权限中间件流程

```
1. 解析 JWT Token 获取用户信息
2. 查询用户的所有角色
3. 合并所有角色的权限
4. 检查当前路由是否需要权限
5. 验证用户是否有对应权限
6. 有权限 → 放行
7. 无权限 → 返回 403
```

### 10.6 分层架构说明

```
Controller  → 接收请求、参数验证、返回响应
     ↓
Logic      → 业务逻辑编排、事务管理
     ↓
Service    → 复杂业务逻辑 (价格计算、同步等)
     ↓
Model      → 数据访问、查询构建
```

**职责边界**：
- **Controller**：只做请求接收和响应返回，不做业务逻辑
- **Logic**：负责业务编排，调用 Model 和 Service，管理事务
- **Service**：封装独立的复杂业务逻辑 (如价格计算服务)
- **Model**：只做数据访问，不写业务逻辑

---

**文档版本**: v7.0 完整增强版  
**最后更新**: 2026-05-09  
**状态**: 完成，可直接用于开发

---

## 附录：数据库表清单

| 序号 | 表名 | 说明 |
|------|------|------|
| 1 | `users` | 用户表 |
| 2 | `roles` | 角色表 |
| 3 | `permissions` | 权限表 |
| 4 | `user_roles` | 用户角色关联表 |
| 5 | `role_permissions` | 角色权限关联表 |
| 6 | `menus` | 菜单表 |
| 7 | `dict_types` | 字典类型表 |
| 8 | `dict_data` | 字典数据表 |
| 9 | `grades` | 等级表 |
| 10 | `categories` | 分类表 |
| 11 | `products` | 商品表 |
| 12 | `suppliers` | 货源表 |
| 13 | `interface_types` | 接口类型模板表 |
| 14 | `interface_configs` | 接口配置表 |
| 15 | `supplier_interfaces` | 供应商接口实例表 |
| 16 | `sync_configs` | 同步配置表 |
| 17 | `orders` | 订单表 |
| 18 | `pay_orders` | 支付订单表 |
| 19 | `recharge_cards` | 充值卡密表 |
| 20 | `secret_prices` | 用户商品密价表 |
| 21 | `pledge_configs` | 质押配置表 |
| 22 | `pledge_records` | 质押记录表 |
| 23 | `announcements` | 公告表 |
| 24 | `ticket_categories` | 工单分类表 |
| 25 | `tickets` | 工单主表 |
| 26 | `ticket_replies` | 工单回复表 |
| 27 | `ticket_attachments` | 工单附件表 |
| 28 | `operation_logs` | 操作日志表 |
| 29 | `push_logs` | 推送日志表 |
| 30 | `sync_logs` | 同步日志表 |
| 31 | `email_logs` | 邮件日志表 |
| 32 | `configs` | 系统配置表 |
| 33 | `attachments` | 附件表 |
| 34 | `cron_jobs` | 定时任务表 |
| 35 | `cron_job_logs` | 定时任务日志表 |
| 36 | `product_change_logs` | 商品变更日志表 |
| 37 | `auto_rules` | 自动管理配置表 |
