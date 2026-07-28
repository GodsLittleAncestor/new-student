# 大一开发环境搭建指南

不写代码的空话讲完了，这篇手把手带你搭好写代码的环境。

---

## 第一步：选操作系统

三种情况的建议：

| 你手上 | 建议 |
|--------|------|
| Windows 笔记本 | 装 WSL2 + VS Code，够用四年 |
| MacBook | 直接开干，自带终端和 Unix 环境 |
| 只有台式机 | Windows + WSL2 或者装双系统（Ubuntu） |

**不要大一上来就格盘装 Linux。** 你还要用 Office、上网课、打游戏。Windows + WSL2 是最平衡的方案。

---

## 第二步：安装 VS Code

去 [code.visualstudio.com](https://code.visualstudio.com/) 下载安装。

装完必装的插件（打开 VS Code → 左侧扩展商店 → 搜索安装）：

| 插件名 | 用途 | 优先级 |
|--------|------|--------|
| Chinese (Simplified) Language Pack | 中文界面 | 必装 |
| C/C++ | C 语言支持 | 必装 |
| Python / Pylance | Python 支持 | 必装 |
| Prettier | 代码自动格式化 | 推荐 |
| GitLens | Git 增强 | 推荐 |
| Markdown Preview Enhanced | 写 Markdown 笔记 | 推荐 |
| One Dark Pro | 好看的暗色主题 | 可选 |

---

## 第三步：装 WSL2（Windows 用户）

WSL2 就是在 Windows 里面跑一个轻量级的 Linux，用来学命令行和跑一些 Linux 才能跑的代码。

### 安装

打开 PowerShell（右键开始菜单 → Windows PowerShell），输入：

```powershell
wsl --install
```

它会自动安装 Ubuntu。装完重启电脑，在开始菜单里会出现一个叫 "Ubuntu" 的应用。打开它，设置一个用户名和密码（密码输入时不显示，正常）。

### 基本命令

打开 Ubuntu 终端，试试这些：

```bash
# 看看当前在哪
pwd

# 看看当前目录有啥
ls

# 进到某个目录
cd /home/你的用户名

# 回到上一级
cd ..

# 创建一个文件夹
mkdir my-code

# 创建一个文件
touch hello.txt

# 看看文件内容
cat hello.txt

# 删除文件
rm hello.txt
```

这些命令你会每天用一百次，一周就熟了。

---

## 第四步：注册 GitHub

GitHub 是全世界程序员放代码的地方。你的账号现在看起来没什么用，但四年后它是你的简历。

1. 去 [github.com](https://github.com/) 注册
2. **用户名认真取**：首选真名全拼（如 zhangwei），次选英文名 + 姓（如 wei-zhang），别叫 `xiaokeai123`
3. 去 [education.github.com/pack](https://education.github.com/pack) 用学校邮箱申请学生包，能免费领一堆付费工具

### 配置 Git

在终端（Windows 用 PowerShell，Mac 用终端）里设置你的名字和邮箱：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

### Git 最简操作流程

每次写完代码后：

```bash
# 1. 看看改了哪些文件
git status

# 2. 把所有改动加入暂存
git add .

# 3. 提交，写一句这次改了什么
git commit -m "完成了登录功能"

# 4. 推送到 GitHub
git push
```

最开始你只需要这四个命令，就能把代码安全地存在 GitHub 上。

---

## 第五步：配置 C 语言环境

### Windows

你已经在学校机房看过 Turbo C 蓝屏界面了吧？别用那个，那是 80 年代的产物。

用 WSL2 里的 Ubuntu 终端：

```bash
# 安装 gcc 编译器
sudo apt update
sudo apt install gcc g++ gdb

# 写一个测试文件
echo '#include <stdio.h>
int main() {
    printf("Hello, World!\\n");
    return 0;
}' > hello.c

# 编译
gcc hello.c -o hello

# 运行
./hello
```

然后在 VS Code 里打开 WSL 里的文件夹，直接用 VS Code 编辑代码。

### Mac

打开终端：

```bash
# 安装 Xcode 命令行工具
xcode-select --install

# 同样的方式测试
gcc hello.c -o hello
./hello
```

---

## 第六步：配置 Python 环境

### 安装 Python

去 [python.org](https://www.python.org/downloads/) 下载最新版（3.12 或更新），安装时勾上 **"Add Python to PATH"**。

验证安装：打开 PowerShell 或终端，输入：

```bash
python --version
# 应该输出 Python 3.12.x 之类的
```

### 写第一个 Python 脚本

新建一个文件 `hello.py`，内容：

```python
print("Hello, 计算机的世界！")

# 试着算点什么
result = 0
for i in range(1, 101):
    result += i
print(f"1 加到 100 的结果是：{result}")

# 试着做个小功能
name = input("你叫什么名字？")
print(f"{name}，欢迎来到计算机的世界！")
```

运行：

```bash
python hello.py
```

---

## 第七步：把一切放到 GitHub 上

你刚才写的 `hello.c` 和 `hello.py`，现在就传到 GitHub：

1. 在 GitHub 网页上点 "New repository"，起个名字叫 `my-first-code`
2. 在本地：

```bash
cd 你的代码文件夹
git init
git add .
git commit -m "我的第一个程序"
git remote add origin https://github.com/你的用户名/my-first-code.git
git push -u origin main
```

成功之后，打开 GitHub 网页，你应该能看到你的代码了。**从这一天起，你写的每一行代码都有痕迹。**

---

## 环境搞好了，然后呢？

环境就绪之后，你可以：

1. 走一遍 CS50 的第一课（B 站搜 "CS50 2024"）
2. 写一个猜数字游戏（随机一个数，让用户猜）
3. 用 Python 写一个命令行计算器

搞定这三件事，你的大一上学期就开了一个好头。
