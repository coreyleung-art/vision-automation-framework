# 企业级视觉识别框架 - Windows 部署与实施指南

**作者**：Manus AI
**日期**：2026年3月14日

本指南将手把手教你如何在 Windows 电脑上部署和运行这套视觉识别框架，控制你的华为 Mate40 手机进行自动化采集。

---

## 第一阶段：环境准备（约 30 分钟）

### 1. 安装 Python 环境
1. 访问 [Python 官网](https://www.python.org/downloads/windows/) 下载 Python 3.10 或 3.11（推荐 3.10.11）。
2. 运行安装程序，**务必勾选 "Add Python to PATH"**。
3. 点击 "Install Now" 完成安装。
4. 打开命令提示符（CMD），输入 `python --version` 确认安装成功。

### 2. 安装 ADB (Android Debug Bridge)
1. 下载 [SDK Platform-Tools](https://developer.android.com/studio/releases/platform-tools)。
2. 解压到 `C:\platform-tools`。
3. 将 `C:\platform-tools` 添加到 Windows 的系统环境变量 PATH 中。
4. 打开 CMD，输入 `adb version` 确认安装成功。

### 3. 安装项目依赖库
打开 CMD，运行以下命令安装所需的 Python 库：
```cmd
pip install opencv-python numpy requests paddleocr paddlepaddle
```
*注：如果下载速度慢，可以加上清华镜像源：`-i https://pypi.tuna.tsinghua.edu.cn/simple`*

---

## 第二阶段：手机连接与配置（约 15 分钟）

### 1. 开启华为 Mate40 的开发者模式
1. 进入手机 **设置** > **关于手机**。
2. 连续点击 **版本号** 7次，直到提示"您已处于开发者模式"。
3. 返回上一级，进入 **系统和更新** > **开发人员选项**。
4. 开启 **USB调试**。
5. 开启 **"仅充电"模式下允许ADB调试**（如果有此选项）。
6. 开启 **指针位置** 和 **显示触摸操作**（可选，方便调试时看点击位置）。

### 2. 连接电脑
1. 用 USB 数据线将手机连接到电脑。
2. 手机上会弹出"是否允许USB调试"，勾选"始终允许这台计算机"，点击**确定**。
3. 打开 CMD，输入 `adb devices`。
4. 如果看到类似 `RKQ1.200826.002    device` 的输出，说明连接成功。记下前面的设备号。

---

## 第三阶段：项目部署与模板准备（约 45 分钟）

### 1. 创建项目目录
在你的电脑上（例如 `D:\AutoScraper`）创建以下目录结构：
```
D:\AutoScraper\
├── main.py                     # 主运行脚本
├── vision_automation_engine.py # 核心引擎
├── huawu_platform_adapter.py   # 花伍适配器
├── config.json                 # 配置文件
├── templates\                  # 模板图片目录
│   └── huawu\                  # 花伍专属模板
│       ├── my_button.png       # "我的"按钮截图
│       ├── all_orders.png      # "全部订单"按钮截图
│       └── ...
└── logs\                       # 运行日志目录
```

### 2. 准备 UI 模板图片（关键步骤！）
这是视觉识别的核心。你需要截取手机屏幕上固定不变的 UI 元素作为模板。

1. **截图**：在手机上打开花伍 App，进入对应页面，使用手机截图功能或通过 ADB 截图：
   ```cmd
   adb shell screencap -p /sdcard/screen.png
   adb pull /sdcard/screen.png D:\AutoScraper\screen.png
   ```
2. **裁剪**：使用 Windows 自带的"画图"或任何截图工具，精确裁剪出需要的按钮或图标。
   - **要求**：只保留按钮本身，尽量不要包含背景杂色或可能变化的文字。
   - **尺寸**：通常在 50x50 到 200x200 像素之间。
3. **保存**：保存为 `.png` 格式，放入 `templates\huawu\` 目录。

**花伍 App 需要准备的模板清单：**
- `my_button.png`：首页右下角的"我的"图标。
- `all_orders.png`："我的"页面中的"全部订单"图标/文字。
- `view_detail.png`：订单列表中的"查看"按钮。
- `order_detail_title.png`：订单详情页顶部的"订单详情"标题（用于确认已进入详情页）。
- `back_button.png`：左上角的返回箭头。

---

## 第四阶段：配置与运行测试（约 30 分钟）

### 1. 配置 config.json
创建一个 `config.json` 文件，填入你的设备号和飞书配置：
```json
{
    "device_id": "你的设备号(通过adb devices获取)",
    "feishu": {
        "app_id": "cli_xxxxxx",
        "app_secret": "xxxxxx",
        "app_token": "xxxxxx",
        "table_id": "tblxxxxxx"
    },
    "template_dir": "templates/huawu"
}
```

### 2. 编写 main.py 启动脚本
创建一个 `main.py` 文件：
```python
import json
import time
from vision_automation_engine import VisionEngine
from huawu_platform_adapter import HuawuAdapter

def main():
    # 1. 加载配置
    with open('config.json', 'r', encoding='utf-8') as f:
        config = json.load(f)
    
    print(f"初始化引擎，连接设备: {config['device_id']}")
    
    # 2. 初始化引擎
    engine = VisionEngine(device_id=config['device_id'])
    
    # 3. 初始化适配器
    adapter = HuawuAdapter(engine, template_dir=config['template_dir'])
    
    # 4. 开始采集
    print("开始采集花伍订单...")
    # max_orders=5 表示先测试采集5个订单
    products = adapter.scrape_all_orders(max_orders=5) 
    
    print(f"采集完成！共获取 {len(products)} 个商品信息。")
    
    # 打印结果看看
    for p in products:
        print(p)
        
    # TODO: 这里可以调用飞书API将 products 写入表格

if __name__ == "__main__":
    main()
```

### 3. 运行测试
1. 确保手机屏幕亮起并解锁。
2. 打开 CMD，进入项目目录：`cd D:\AutoScraper`
3. 运行脚本：`python main.py`
4. 观察手机屏幕，它应该会自动打开花伍，点击进入订单，并开始滑动采集。

---

## 第五阶段：设置定时任务（实现完全自动化）

当测试跑通后，你可以设置 Windows 任务计划程序，让它每小时自动运行。

1. 创建一个 `run.bat` 批处理文件：
   ```bat
   @echo off
   cd /d D:\AutoScraper
   python main.py >> logs\run.log 2>&1
   ```
2. 按 `Win + R`，输入 `taskschd.msc` 打开任务计划程序。
3. 点击右侧的 **创建任务...**。
4. **常规**：名称填 "花伍自动采集"，勾选"不管用户是否登录都要运行"。
5. **触发器**：新建，选择"每天"，高级设置中勾选"重复任务间隔"，选择"1小时"，持续时间"无限期"。
6. **操作**：新建，程序或脚本选择你刚才创建的 `run.bat`。
7. 保存并输入 Windows 密码。

---

## 常见问题排查 (Troubleshooting)

**Q: 提示 "ADB device not found"**
A: 检查 USB 线是否连接好，手机是否开启了 USB 调试，重新插拔并允许调试。

**Q: 脚本卡住不动，或者点击了错误的位置**
A: 通常是模板匹配失败。检查 `templates` 目录下的截图是否清晰，是否包含了太多背景。尝试重新截图并裁剪。

**Q: OCR 识别出的文字是乱码或不准确**
A: 可能是手机屏幕分辨率导致截图模糊。可以在 `vision_automation_engine.py` 中调整 OCR 的参数，或者确保手机处于亮屏且无遮挡状态。

**Q: 如何适配美团或淘宝？**
A: 复制 `huawu_platform_adapter.py`，重命名为 `meituan_platform_adapter.py`。修改里面的 `navigate_to_orders`、`extract_order_list` 等方法，并准备美团专属的 UI 模板图片放入 `templates\meituan\` 目录。
