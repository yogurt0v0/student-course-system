
## 3. 课程表 (Course)
| 字段名 | 数据类型 | 约束 | 说明 |
| :--- | :--- | :--- | :--- |
| course_id | VARCHAR(20) | PRIMARY KEY, NOT NULL | 课程号（主键） |
| course_name| VARCHAR(100)| NOT NULL | 课程名称 |
| teacher_id | VARCHAR(20) | FOREIGN KEY | 授课教师编号（外键）|
| credits | DECIMAL(3,1) | NOT NULL | 学分 |

## 4. 选课成绩表 (Grade)
| 字段名 | 数据类型 | 约束 | 说明 |
| :--- | :--- | :--- | :--- |
| record_id | INT | PRIMARY KEY, AUTO_INCREMENT | 记录流水号（主键）|
| student_id | VARCHAR(20) | FOREIGN KEY, NOT NULL | 学号（外键关联学生表）|
| course_id | VARCHAR(20) | FOREIGN KEY, NOT NULL | 课程号（外键关联课程表）|
| score | DECIMAL(5,2) | CHECK (score >= 0 AND score <= 100)| 成绩 |