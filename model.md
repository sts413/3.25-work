
-- ============================
-- 学生选课系统 - 数据库初始化
-- ============================

-- 1️⃣ 创建数据库（如果不存在）
CREATE DATABASE IF NOT EXISTS student_system 
CHARACTER SET utf8mb4 
COLLATE utf8mb4_unicode_ci;

-- 2️⃣ 切换到该数据库 ⭐ 必须执行
USE student_system;

-- 3️⃣ 创建学生表
CREATE TABLE student (
    stu_id          VARCHAR(20)     NOT NULL COMMENT '学号',
    stu_name        VARCHAR(50)     NOT NULL COMMENT '姓名',
    gender          ENUM('男','女','未知') DEFAULT '未知' COMMENT '性别',
    birth_date      DATE            NULL     COMMENT '出生日期',
    major           VARCHAR(100)    NOT NULL COMMENT '专业',
    class_name      VARCHAR(50)     NOT NULL COMMENT '班级',
    enrollment_year YEAR            NOT NULL COMMENT '入学年份',
    phone           VARCHAR(20)     UNIQUE   COMMENT '手机号',
    email           VARCHAR(100)    UNIQUE   COMMENT '邮箱',
    created_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    PRIMARY KEY (stu_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='学生信息表';

-- 4️⃣ 创建教师表
CREATE TABLE teacher (
    teacher_id      VARCHAR(20)     NOT NULL COMMENT '教师工号',
    teacher_name    VARCHAR(50)     NOT NULL COMMENT '姓名',
    gender          ENUM('男','女','未知') DEFAULT '未知' COMMENT '性别',
    title           VARCHAR(50)     DEFAULT '讲师' COMMENT '职称',
    department      VARCHAR(100)    NOT NULL COMMENT '所属院系',
    research_field  VARCHAR(200)    NULL     COMMENT '研究方向',
    hire_date       DATE            NOT NULL COMMENT '入职日期',
    phone           VARCHAR(20)     UNIQUE   COMMENT '办公电话',
    email           VARCHAR(100)    UNIQUE   COMMENT '工作邮箱',
    created_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at      TIMESTAMP       DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    PRIMARY KEY (teacher_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='教师信息表';

-- 5️⃣ 验证：查看已创建的表
SHOW TABLES;

