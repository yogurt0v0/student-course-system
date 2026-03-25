## 1. 学生表 (Student)
| 字段名 | 数据类型 | 约束 | 说明 |
| :--- | :--- | :--- | :--- |
| stu_id | VARCHAR(20) | PRIMARY KEY, NOT NULL | 学号（主键） |
| name | VARCHAR(50) | NOT NULL | 姓名 |
| gender | ENUM('M', 'F') | | 性别 |
| age | INT | CHECK (age >= 16) | 年龄 |

## 2. 教师表 (Teacher)
| 字段名 | 数据类型 | 约束 | 说明 |
| :--- | :--- | :--- | :--- |
| teacher_id | VARCHAR(20) | PRIMARY KEY, NOT NULL | 教师工号（主键） |
| name | VARCHAR(50) | NOT NULL | 姓名 |
| department | VARCHAR(100) | | 所属院系 |