### 本项目仅供学习交流

### 技术栈
- C#
- SQL Server
- Winform

### 运行环境
- VisualStudio 2017-2026
- SQL Server 2017-2026


### 功能说明
>基本功能包括管理员登录注册，图书信息的增加、删除、查找、修改，图书借阅和归还库存的统计等。
- 管理员登录、注册：管理员可以注册和登录使用该系统。
- 图书增加：当有新书籍引入时，管理员可以将图书信息全部录入系统。
- 图书修改：当图书有变动，如库存总量变化等管理员可修改系统数据。
- 图书查找：管理员可以对系统内的图书查找，可以通过类型、书名、图书编号分别进行不同需要的查找。
- 图书删除：对销毁或者淘汰书籍进行删除出系统。
- 图书借出：当图书被借出，对应书籍系统中库存减少
- 图书归还：当图书被归还时，对应书籍系统中库存增加

<img width="733" height="343" alt="image" src="https://github.com/user-attachments/assets/002e0d41-b8cd-42b0-a274-348d4f57fd50" />



### 系统用例图

<img width="733" height="594" alt="image" src="https://github.com/user-attachments/assets/02c36067-169c-457b-b12c-33696f6dd777" />

### 数据库配置

>打开SQL Server management ，新建一个数据库，命名自己随意，然后新建查询，将下面的sql语句复制过去点击运行即可建立初始数据表

```sql
CREATE TABLE [dbo].[Book] (
    [图书编号] INT           IDENTITY (2020, 1) NOT NULL,
    [书名]   NVARCHAR (10) NULL,
    [主编]   NVARCHAR (50) NULL,
    [出版社]  NVARCHAR (50) NULL,
    [分类]   NVARCHAR (50) NULL,
    [数量]   NVARCHAR (50) NULL,
    [来源]   NVARCHAR (50) NULL,
    [封面]   IMAGE         NULL,
    PRIMARY KEY CLUSTERED ([图书编号] ASC)
);

CREATE TABLE [dbo].[Login] (
    [账号] NVARCHAR (50) NOT NULL,
    [密码] NVARCHAR (50) NULL,
    [昵称] NVARCHAR (50) NULL,
    PRIMARY KEY CLUSTERED ([账号] ASC)
);


SET IDENTITY_INSERT [dbo].[Book] ON
INSERT INTO [dbo].[Book] ([图书编号], [书名], [主编], [出版社], [分类], [数量], [来源], [封面]) VALUES (2020, N'C语言', N'王海', N'重庆大学出版社', N'科技', N'56', N'社会', NULL)
INSERT INTO [dbo].[Book] ([图书编号], [书名], [主编], [出版社], [分类], [数量], [来源], [封面]) VALUES (2021, N'计算机网络', N'李明', N'重庆大学出版社', N'教育', N'166', N'其他', NULL)
INSERT INTO [dbo].[Book] ([图书编号], [书名], [主编], [出版社], [分类], [数量], [来源], [封面]) VALUES (2022, N'专业英语', N'夏至', N'重庆大学出版社', N'外刊', N'88', N'其他', NULL)
INSERT INTO [dbo].[Book] ([图书编号], [书名], [主编], [出版社], [分类], [数量], [来源], [封面]) VALUES (2023, N'软件体系结构', N'铭泰', N'清华大学出版社', N'教育', N'95', N'其他', NULL)
INSERT INTO [dbo].[Book] ([图书编号], [书名], [主编], [出版社], [分类], [数量], [来源], [封面]) VALUES (2024, N'操作系统', N'丹迪', N'清华大学出版社', N'科技', N'787', N'其他', NULL)
SET IDENTITY_INSERT [dbo].[Book] OFF
```

>然后在Visual studio里面打开DBhelper，自己设置数据库连接字符串


<img width="1485" height="1011" alt="image" src="https://github.com/user-attachments/assets/4527d1b6-25e3-4394-a78f-c12b858ddb2f" />


>获取数据库连接字符串的教程可以参考以下方法

<img width="1459" height="979" alt="image" src="https://github.com/user-attachments/assets/85f52191-ed30-4281-9759-07061c03606a" />

<img width="1231" height="854" alt="image" src="https://github.com/user-attachments/assets/ca537e76-00a6-49d6-ba8b-cd18e0f45a14" />

<img width="771" height="757" alt="image" src="https://github.com/user-attachments/assets/0b056e63-c635-43d6-8984-53fe14608ed4" />


<img width="760" height="918" alt="image" src="https://github.com/user-attachments/assets/fa724add-b13d-48c3-a823-757579730a2a" />

<img width="715" height="888" alt="image" src="https://github.com/user-attachments/assets/03dfb6e3-f116-40b6-b172-eeb87be3fb3b" />

<img width="719" height="904" alt="image" src="https://github.com/user-attachments/assets/d787db17-a703-4da0-ba7e-150706e5ece8" />

