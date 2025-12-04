# 曾学阳 Week1 实验报告

## 1. 实验任务

本周实验的核心任务为完成 Windows 11 与 Ubuntu 20.04 双系统的安装与切换、搭建 VSCode 的 C 语言开发环境、掌握 Git 基础操作并完成作业上传、配置系统时间同步与 GRUB 启动项、使用 Markdown 编写并提交实验报告，最终将所有成果同步至 GitHub 对应小组仓库。

## 2. 实现过程

### 2.1 双系统安装（Win11 + Ubuntu20.04）

1. **前期准备**
   - 准备一个 8G 及以上容量的 U 盘，通过 rufus 工具将 Ubuntu20.04 镜像写入 U 盘，制作成系统安装盘；
   - 在 Windows 11 系统中，打开**磁盘管理工具**，压缩出 195.31GB 的未分配空间（用于 Ubuntu 系统安装），截图如下：
   ![Windows磁盘管理工具-未分配空间](screenshots/screenshot1.png){width="600"}

2. **BIOS设置**
   - 重启电脑并进入 BIOS 界面（按 F2 键），关闭 Secure Boot 功能，同时调整启动顺序，将 U 盘设置为第一启动项。

3. **Ubuntu手动分区**
   - 进入 Ubuntu 安装界面后，选择"其他选项"进行手动分区：
     - 划分 200M 的 EFI 分区，格式为 FAT32，用于系统引导；
     - 划分 8G 的 SWAP 分区，作为虚拟内存；
     - 剩余空间设置为 EXT4 格式的 Root 分区，挂载点为"/"。

4. **系统安装与启动测试**
   - 完成分区后，按照向导完成 Ubuntu 系统安装；
   - 安装完成后，进入 Ubuntu 系统初始配置界面，可选择安装 VSCode、Zoom 等常用工具，截图如下：
   ![Ubuntu初始配置界面](screenshots/screenshot2.png){width="600"}
   - 重启电脑后，通过 GRUB 启动菜单切换系统，成功进入 Ubuntu 桌面，截图如下：
   ![Ubuntu系统桌面](screenshots/screenshot3.png){width="600"}

### 2.2 系统配置（时间同步 + GRUB设置）

#### 2.2.1 系统时间同步

双系统安装后可能出现时间不一致问题，通过以下步骤同步时间：

1. 在 Ubuntu 终端中安装时间同步工具：

   ```bash
   sudo apt install ntpdate
   ```

2. 同步 Windows 时间服务器：

   ```bash
   sudo ntpdate time.windows.com
   ```



#### 2.2.2 GRUB启动项配置

修改 GRUB 启动菜单的默认选项与等待时间：

1. 打开 GRUB 配置文件：

   ```bash
   sudo gedit /etc/default/grub
   ```

2. 核心参数说明（如截图6所示）：
   - `GRUB_DEFAULT=2`：设置默认启动项（2代表windows）；
   - `GRUB_TIMEOUT=5`：设置启动菜单等待时间（单位：秒）；

3. 修改后执行以下命令生效：

   ```bash
   sudo update-grub
   ```


### 2.3 VSCode安装与C语言环境配置

1. **VSCode安装**
   - 方式 1：在 Ubuntu 初始配置界面（截图1）中，直接勾选"code"（VSCode）并安装；
   - 方式 2：在 Ubuntu 终端中执行命令 `sudo apt install code` 完成安装。

2. **扩展插件安装**
   - 打开 VSCode，在扩展商店中安装**C/C++**、**C/C++ Extension Pack** 插件，为 C 语言开发提供语法提示与调试支持。

3. **Hello World程序运行**
   - 新建 `helloworld.c` 文件，写入代码并运行，终端成功输出"Hello, World!"，截图如下：
   ![C程序运行结果](screenshots/screenshot4.png){width="600"}
   - 核心代码：

     ```c
     #include<stdio.h>
     int main() {
         printf("Hello, World!\n");
         return 0;
     }
     ```

### 2.4 Git基础操作与作业上传

1. **Git环境配置**
   - 在终端中执行命令配置个人信息：
   
   ```bash
   git config --global user.name "16224@xueyangzeng "
   git config --global user.email "1622418080zxy@gmail.com"
   ```

2. **仓库初始化与上传流程**
   - 点击对应小组的 GitHub 仓库链接，申请加入小组仓库；
   - 在本地创建作业文件夹，初始化 Git 仓库：`git init`；
   - 将实验报告、截图等文件放入文件夹，执行 `git add .` 将文件加入暂存区；
   - 提交文件到本地仓库：`git commit -m "week1 submit"`；
   - 关联远程仓库：`git remote add origin https://github.com/2025BIUHcourse/week1-1622418080.git`（替换为实际仓库地址）；
   - 切换分支为主分支：`git branch -M main`；
   - 推送文件到远程仓库：`git push -u origin main`，完成作业上传。

### 2.5 Markdown实验报告编写

按照实验报告要求，依次撰写实现过程、问题记录、模块理解等内容，严格遵循 Markdown 语法，使用标题层级区分内容模块，用代码块展示命令与代码，用图片标签插入截图说明，完成报告初稿（周五）与终稿（周日）的编写。

## 3. 遇到的问题与解决方法

### 3.1 双系统安装后无法进入Windows系统

- **问题现象**：安装 Ubuntu 后，GRUB 菜单中没有出现 Windows 系统，导致无法切换到 Windows。
- **原因分析**：可能在 Ubuntu 安装时，GRUB 配置未能正确识别 Windows 系统的引导项。
- **解决方法**：通过 Ubuntu 进入终端，执行以下命令重新生成 GRUB 配置文件： `sudo update-grub`，然后重启计算机，GRUB 菜单中便能正确显示 Windows 系统。

### 3.2 VSCode运行C程序提示"无编译器"

- **问题现象**：点击运行 `helloworld.c` 文件时，VSCode 提示未找到 C 编译器。
- **原因分析**：Ubuntu 系统未安装 gcc 编译工具。
- **解决方法**：在终端执行 `sudo apt install build-essential`，安装 gcc 等编译工具，重启 VSCode 后可正常编译运行程序。

### 3.3 双系统时间不一致

- **问题现象**：切换到 Windows 系统后，时间显示与实际不符（相差8小时）。
- **原因分析**：Ubuntu 默认使用 UTC 时间，Windows 使用本地时间，导致时间差。
- **解决方法**：通过以下命令同步时间：`sudo ntpdate time.windows.com` 这样可以确保 Ubuntu 的时间与 Windows 系统同步。

## 4. 总结与心得

本周的实验让我深入了解了双系统安装的全过程，并在实践中掌握了系统分区、GRUB 配置以及系统引导的相关知识。通过在 Ubuntu 上配置 VSCode 开发环境，我也熟悉了在 Linux 系统中进行 C 语言开发的流程，提升了自己对 Linux 操作系统的使用技能。

通过 Git 版本控制的学习，我更加了解了代码的管理和协作流程，学会了如何在团队中高效地进行代码提交与合并。实验过程中，我还解决了一些常见的配置问题，如时间同步和引导项配置，掌握了排查系统问题的基本方法。

这次实验不仅帮助我巩固了操作系统的基础知识，还让我对开发工具和版本控制的实际应用有了更深入的理解。接下来，我将继续积累更多实践经验，提升自己在开发和系统配置方面的能力。
