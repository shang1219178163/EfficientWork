# **SQL 常用函数总结（MySQL）**

SQL 函数用于对数据进行计算、转换、格式化、统计和处理。MySQL 函数可以按照功能划分为：

1. 字符串函数（String Functions）
2. 数值函数（Numeric Functions）
3. 日期时间函数（Date and Time Functions）
4. 聚合函数（Aggregate Functions）
5. 流程控制函数（Flow Control Functions）
6. 类型转换函数（Type Conversion Functions）
7. NULL 处理函数（NULL Functions）
8. JSON 函数（JSON Functions）

## **1. 字符串函数**

用于处理字符串，例如拼接、截取、替换、查找等。

| 函数              | 说明        | 示例                                   |
| --------------- | --------- | ------------------------------------ |
| `CONCAT()`      | 拼接字符串     | `CONCAT('Hello', ' SQL')`            |
| `CONCAT_WS()`   | 指定分隔符拼接   | `CONCAT_WS('-', '2026', '11', '29')` |
| `LENGTH()`      | 获取字符串字节长度 | `LENGTH('Hello')`                    |
| `CHAR_LENGTH()` | 获取字符数量    | `CHAR_LENGTH('你好')`                  |
| `UPPER()`       | 转大写       | `UPPER('hello')`                     |
| `LOWER()`       | 转小写       | `LOWER('HELLO')`                     |
| `TRIM()`        | 去除两端空格    | `TRIM(' hello ')`                    |
| `LTRIM()`       | 去除左侧空格    | `LTRIM(' hello')`                    |
| `RTRIM()`       | 去除右侧空格    | `RTRIM('hello ')`                    |
| `SUBSTRING()`   | 截取字符串     | `SUBSTRING('Hello', 1, 3)`           |
| `LEFT()`        | 从左侧截取     | `LEFT('Hello', 2)`                   |
| `RIGHT()`       | 从右侧截取     | `RIGHT('Hello', 2)`                  |
| `REPLACE()`     | 替换字符串     | `REPLACE('abc', 'a', 'x')`           |
| `INSTR()`       | 查找子字符串位置  | `INSTR('Hello', 'l')`                |
| `LOCATE()`      | 查找子字符串位置  | `LOCATE('l', 'Hello')`               |
| `REVERSE()`     | 字符串反转     | `REVERSE('abc')`                     |
| `LPAD()`        | 左侧填充      | `LPAD('5', 3, '0')`                  |
| `RPAD()`        | 右侧填充      | `RPAD('5', 3, '0')`                  |

**示例：**

```
SELECT
    CONCAT(first_name, ' ', last_name) AS full_name,
    UPPER(name) AS upper_name,
    CHAR_LENGTH(name) AS name_length,
    TRIM(name) AS trimmed_name
FROM employee;
```

注意：

- `LENGTH()`：返回字节数。
- `CHAR_LENGTH()`：返回字符数。
- 中文 UTF-8 字符通常占用 3 个字节，因此两个中文字符通常 `LENGTH()` 为 6，而 `CHAR_LENGTH()` 为 2。

## **2. 数值函数**

用于数学计算、数值取整和随机数生成。

| 函数           | 说明    | 示例                     |
| ------------ | ----- | ---------------------- |
| `ABS()`      | 绝对值   | `ABS(-10)`             |
| `ROUND()`    | 四舍五入  | `ROUND(3.14159, 2)`    |
| `CEIL()`     | 向上取整  | `CEIL(3.14)`           |
| `CEILING()`  | 向上取整  | `CEILING(3.14)`        |
| `FLOOR()`    | 向下取整  | `FLOOR(3.99)`          |
| `TRUNCATE()` | 截断小数  | `TRUNCATE(3.14159, 2)` |
| `MOD()`      | 取余    | `MOD(10, 3)`           |
| `POWER()`    | 幂运算   | `POWER(2, 3)`          |
| `SQRT()`     | 平方根   | `SQRT(16)`             |
| `RAND()`     | 随机数   | `RAND()`               |
| `SIGN()`     | 返回符号  | `SIGN(-10)`            |
| `GREATEST()` | 返回最大值 | `GREATEST(1, 5, 3)`    |
| `LEAST()`    | 返回最小值 | `LEAST(1, 5, 3)`       |

**示例：**

```
SELECT
    ROUND(99.456, 2),       -- 99.46
    CEIL(3.14),             -- 4
    FLOOR(3.99),            -- 3
    MOD(10, 3),             -- 1
    ABS(-100);              -- 100
```

## **3. 日期时间函数**

用于获取当前时间、日期计算、日期格式化和时间差计算。

| 函数                    | 说明           | 示例                                         |
| --------------------- | ------------ | ------------------------------------------ |
| `NOW()`               | 当前日期和时间      | `NOW()`                                    |
| `CURDATE()`           | 当前日期         | `CURDATE()`                                |
| `CURTIME()`           | 当前时间         | `CURTIME()`                                |
| `CURRENT_TIMESTAMP()` | 当前时间戳对应的日期时间 | `CURRENT_TIMESTAMP()`                      |
| `YEAR()`              | 获取年份         | `YEAR(NOW())`                              |
| `MONTH()`             | 获取月份         | `MONTH(NOW())`                             |
| `DAY()`               | 获取日期         | `DAY(NOW())`                               |
| `HOUR()`              | 获取小时         | `HOUR(NOW())`                              |
| `MINUTE()`            | 获取分钟         | `MINUTE(NOW())`                            |
| `SECOND()`            | 获取秒          | `SECOND(NOW())`                            |
| `DATE()`              | 提取日期部分       | `DATE(NOW())`                              |
| `TIME()`              | 提取时间部分       | `TIME(NOW())`                              |
| `DAYOFWEEK()`         | 获取星期几        | `DAYOFWEEK(NOW())`                         |
| `DAYNAME()`           | 获取星期名称       | `DAYNAME(NOW())`                           |
| `DATEDIFF()`          | 计算日期相差天数     | `DATEDIFF('2026-12-01', '2026-11-29')`     |
| `TIMESTAMPDIFF()`     | 计算时间差        | `TIMESTAMPDIFF(DAY, start_time, end_time)` |
| `DATE_ADD()`          | 日期增加         | `DATE_ADD(NOW(), INTERVAL 7 DAY)`          |
| `DATE_SUB()`          | 日期减少         | `DATE_SUB(NOW(), INTERVAL 1 MONTH)`        |
| `LAST_DAY()`          | 获取当月最后一天     | `LAST_DAY(NOW())`                          |
| `DATE_FORMAT()`       | 日期格式化        | `DATE_FORMAT(NOW(), '%Y-%m-%d')`           |
| `STR_TO_DATE()`       | 字符串转日期       | `STR_TO_DATE('2026-11-29', '%Y-%m-%d')`    |
| `UNIX_TIMESTAMP()`    | 转 Unix 时间戳   | `UNIX_TIMESTAMP(NOW())`                    |
| `FROM_UNIXTIME()`     | 时间戳转日期       | `FROM_UNIXTIME(1795900000)`                |

**示例：**

```
SELECT
    NOW() AS current_time,
    CURDATE() AS current_date,
    YEAR(NOW()) AS year,
    MONTH(NOW()) AS month,
    DATE_FORMAT(NOW(), '%Y-%m-%d') AS formatted_date;
```

**日期增加与减少：**

```
-- 增加 7 天
SELECT DATE_ADD(NOW(), INTERVAL 7 DAY);

-- 减少 1 个月
SELECT DATE_SUB(NOW(), INTERVAL 1 MONTH);

-- 计算两个日期相差多少天
SELECT DATEDIFF('2026-12-01', '2026-11-29');

-- 计算两个时间相差多少小时
SELECT TIMESTAMPDIFF(HOUR, '2026-11-28 10:00:00', '2026-11-29 10:00:00');
```

常见日期格式符：

| 格式符  | 含义     | 示例     |
| ---- | ------ | ------ |
| `%Y` | 四位年份   | 2026   |
| `%y` | 两位年份   | 26     |
| `%m` | 两位月份   | 11     |
| `%d` | 两位日期   | 29     |
| `%H` | 24 小时制 | 15     |
| `%h` | 12 小时制 | 03     |
| `%i` | 分钟     | 30     |
| `%s` | 秒      | 45     |
| `%W` | 星期名称   | Sunday |

## **4. 聚合函数**

聚合函数用于对多条记录进行统计计算，通常配合 `GROUP BY` 使用。

| 函数        | 说明     |
| --------- | ------ |
| `COUNT()` | 统计记录数量 |
| `SUM()`   | 求和     |
| `AVG()`   | 求平均值   |
| `MAX()`   | 最大值    |
| `MIN()`   | 最小值    |

**示例：**

```
SELECT
    COUNT(*) AS total,
    SUM(salary) AS total_salary,
    AVG(salary) AS avg_salary,
    MAX(salary) AS max_salary,
    MIN(salary) AS min_salary
FROM employee;
```

**配合 GROUP BY：**

```
SELECT
    department_id,
    COUNT(*) AS employee_count,
    AVG(salary) AS avg_salary
FROM employee
GROUP BY department_id;
```

注意：

- `COUNT(*)`：统计所有记录。
- `COUNT(column)`：只统计该列非 NULL 的记录。
- `SUM()`、`AVG()`、`MAX()`、`MIN()` 默认忽略 NULL。

## **5. 流程控制函数**

用于根据条件返回不同结果，类似编程语言中的 `if / else` 和 `switch`。

| 函数          | 说明           |
| ----------- | ------------ |
| `IF()`      | 简单条件判断       |
| `IFNULL()`  | NULL 替换      |
| `NULLIF()`  | 两值相等时返回 NULL |
| `CASE WHEN` | 多条件判断        |

**IF：**

```
SELECT
    name,
    IF(gender = 1, '男', '女') AS gender_name
FROM employee;
```

**CASE WHEN：**

```
SELECT
    name,
    CASE
        WHEN salary >= 10000 THEN '高级'
        WHEN salary >= 5000 THEN '中级'
        ELSE '初级'
    END AS salary_level
FROM employee;
```

`CASE WHEN` 比较适合复杂的业务判断。

## **6. NULL 处理函数**

NULL 表示缺失或未知的数据，不等于 0，也不等于空字符串。

| 函数           | 说明            | 示例                     |
| ------------ | ------------- | ---------------------- |
| `IFNULL()`   | NULL 时返回默认值   | `IFNULL(phone, '未填写')` |
| `COALESCE()` | 返回第一个非 NULL 值 | `COALESCE(a, b, c)`    |
| `NULLIF()`   | 两值相等时返回 NULL  | `NULLIF(a, b)`         |
| `ISNULL()`   | 判断是否为 NULL    | `ISNULL(phone)`        |

**示例：**

```
SELECT
    name,
    IFNULL(phone, '未填写') AS phone
FROM employee;
```

多个字段依次兜底：

```
SELECT
    COALESCE(phone, email, '暂无联系方式') AS contact
FROM employee;
```

判断 NULL 必须使用：

```
-- 正确
WHERE phone IS NULL;

-- 正确
WHERE phone IS NOT NULL;

-- 错误
WHERE phone = NULL;
```

## **7. 类型转换函数**

用于不同数据类型之间的转换。

| 函数          | 说明     | 示例                         |
| ----------- | ------ | -------------------------- |
| `CAST()`    | 转换数据类型 | `CAST('123' AS UNSIGNED)`  |
| `CONVERT()` | 转换数据类型 | `CONVERT('123', UNSIGNED)` |

**示例：**

```
SELECT
    CAST('123' AS UNSIGNED) AS number_value,
    CAST(123 AS CHAR) AS string_value,
    CAST('2026-11-29' AS DATE) AS date_value;
```

常见转换类型：

- `SIGNED`：有符号整数
- `UNSIGNED`：无符号整数
- `CHAR`：字符串
- `DATE`：日期
- `DATETIME`：日期时间
- `DECIMAL(10, 2)`：定点数

## **8. JSON 函数**

MySQL 支持 JSON 数据类型以及相关操作函数。

| 函数                | 说明              |
| ----------------- | --------------- |
| `JSON_OBJECT()`   | 创建 JSON 对象      |
| `JSON_ARRAY()`    | 创建 JSON 数组      |
| `JSON_EXTRACT()`  | 提取 JSON 数据      |
| `JSON_SET()`      | 设置 JSON 字段      |
| `JSON_INSERT()`   | 插入 JSON 字段      |
| `JSON_REPLACE()`  | 替换已有 JSON 字段    |
| `JSON_REMOVE()`   | 删除 JSON 字段      |
| `JSON_CONTAINS()` | 判断 JSON 是否包含指定值 |
| `JSON_LENGTH()`   | 获取 JSON 长度      |
| `JSON_VALID()`    | 判断 JSON 格式是否合法  |

**示例：**

```
-- 创建 JSON 对象
SELECT JSON_OBJECT(
    'name', 'Shang',
    'age', 28
);

-- 创建 JSON 数组
SELECT JSON_ARRAY(1, 2, 3);

-- 提取 JSON 字段
SELECT JSON_EXTRACT(
    '{"name": "Shang", "age": 28}',
    '$.name'
);

-- 修改 JSON 字段
SELECT JSON_SET(
    '{"name": "Shang", "age": 28}',
    '$.age',
    30
);
```

## **9. 常用函数速查表**

开发过程中最值得优先掌握的函数：

| 分类   | 函数              | 典型应用     |
| ---- | --------------- | -------- |
| 字符串  | `CONCAT()`      | 拼接姓名     |
| 字符串  | `CHAR_LENGTH()` | 统计字符数量   |
| 字符串  | `SUBSTRING()`   | 截取字符串    |
| 字符串  | `REPLACE()`     | 替换内容     |
| 数值   | `ROUND()`       | 金额保留两位小数 |
| 数值   | `ABS()`         | 绝对值      |
| 数值   | `MOD()`         | 奇偶判断     |
| 日期   | `NOW()`         | 创建时间     |
| 日期   | `DATE_FORMAT()` | 日期格式化    |
| 日期   | `DATEDIFF()`    | 计算日期差    |
| 日期   | `DATE_ADD()`    | 计算到期时间   |
| 聚合   | `COUNT()`       | 统计数量     |
| 聚合   | `SUM()`         | 统计总金额    |
| 聚合   | `AVG()`         | 平均值      |
| 流程控制 | `IF()`          | 简单条件判断   |
| 流程控制 | `CASE WHEN`     | 多条件判断    |
| NULL | `COALESCE()`    | 多字段兜底    |
| 转换   | `CAST()`        | 数据类型转换   |

## **10. 实际开发中的综合示例**

以订单表 `trade_order` 为例：

```
CREATE TABLE trade_order (
    id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT UNSIGNED NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    status TINYINT NOT NULL DEFAULT 0,
    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**需求：统计每个月的订单情况。**

```
SELECT
    DATE_FORMAT(created_at, '%Y-%m') AS month,
    COUNT(*) AS order_count,
    SUM(amount) AS total_amount,
    ROUND(AVG(amount), 2) AS avg_amount,
    MAX(amount) AS max_amount,
    MIN(amount) AS min_amount,
    SUM(IF(status = 1, amount, 0)) AS paid_amount
FROM trade_order
GROUP BY DATE_FORMAT(created_at, '%Y-%m')
ORDER BY month DESC;
```

**需求：查询最近 7 天的订单。**

```
SELECT *
FROM trade_order
WHERE created_at >= DATE_SUB(NOW(), INTERVAL 7 DAY);
```

**需求：查询订单状态名称。**

```
SELECT
    id,
    amount,
    CASE status
        WHEN 0 THEN '待支付'
        WHEN 1 THEN '已支付'
        WHEN 2 THEN '已取消'
        ELSE '未知状态'
    END AS status_name
FROM trade_order;
```

## **11. 函数使用注意事项**

1. **函数与索引**：尽量避免在索引字段上直接使用函数，否则可能导致索引无法有效使用。
   ```
   -- 不推荐
   WHERE DATE(created_at) = '2026-11-29';

   -- 推荐
   WHERE created_at >= '2026-11-29 00:00:00'
     AND created_at < '2026-11-30 00:00:00';
   ```
2. **金额计算**：金额优先使用 `DECIMAL`，避免使用 `FLOAT`、`DOUBLE` 处理精确金额。
3. **NULL 判断**：使用 `IS NULL`、`IS NOT NULL`，不要使用 `= NULL`。
4. **聚合函数**：注意 `COUNT(*)` 与 `COUNT(column)` 的区别。
5. **日期计算**：优先使用 `DATE_ADD()`、`DATE_SUB()`、`TIMESTAMPDIFF()` 等日期函数，避免自行拼接日期字符串。
6. **数据库时间**：注意数据库服务器时区与应用服务器时区保持一致。

## **12. SQL 函数与普通 SQL 语句的区别**

| 类型  | 作用      | 示例                           |
| --- | ------- | ---------------------------- |
| DDL | 定义数据库结构 | `CREATE`、`ALTER`、`DROP`      |
| DML | 操作数据    | `INSERT`、`UPDATE`、`DELETE`   |
| DQL | 查询数据    | `SELECT`                     |
| DCL | 控制访问权限  | `GRANT`、`REVOKE`             |
| TCL | 控制事务    | `COMMIT`、`ROLLBACK`          |
| 函数  | 处理和计算数据 | `COUNT()`、`NOW()`、`CONCAT()` |

**学习建议：**

建议优先掌握字符串、日期时间、聚合、流程控制、NULL 处理这五类函数。它们在日常 MySQL + Python + SQLAlchemy 后端开发中使用频率最高。

另外需要区分：`COUNT()` 是聚合函数，`NOW()` 是日期时间函数，`CONCAT()` 是字符串函数，而 `CREATE TABLE` 是 SQL 语句，不是函数。