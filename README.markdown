# Slitherlink – Professional Puzzle Game

## English

### Overview
**Slitherlink – Professional Edition** is a sleek, modern desktop implementation of the classic *Slitherlink* (also known as *Loop the Loop*) puzzle game. Built with **Python** and **PyQt6**, it features a stunning **graphics-based interface** using `QGraphicsView`, real-time line drawing, intelligent puzzle generation, multilingual support, and dynamic theming — delivering a premium experience for logic puzzle enthusiasts.

### Key Features
- **Interactive Dot & Line System**: Click between dots to draw or erase loop segments.
- **Dynamic Grid Sizes**: 5×5, 7×7, 10×10, and 15×15 puzzles with adaptive scaling.
- **Smart Puzzle Generator**: Randomly places clues (0–3) with valid, solvable loops.
- **Visual Feedback**:
  - **Blue lines** → Active
  - **Gray lines** → Inactive
  - **Red lines** → Mistake (if invalid)
  - **Green lines** → Hint
- **Real-Time Stats**:
  - Timer (MM:SS)
  - Mistake counter
  - Smooth progress bar
- **Hint System**: Reveals one correct line segment.
- **Check Progress**: Validate current loop state.
- **Multilingual UI**: Full support for **English**, **فارسی (RTL)**, **中文**, and **Русский**.
- **5 Stunning Themes**:
  - Windows Default
  - Light
  - Dark
  - Blue
  - Red
- **RTL Layout Support**: Automatic right-to-left for Persian.
- **Victory Celebration**: Displays completion time upon solving.

### Requirements
- Python 3.8+
- PyQt6

### Installation
1. Ensure Python is installed.
2. Install dependency:
   ```bash
   pip install PyQt6
   ```
3. Run the game:
   ```bash
   python slitherlink.py
   ```

### Usage
- **Draw Loop**: Click any line between two dots to activate/deactivate.
- **Select Grid Size**: Choose from 5×5 to 15×15 via dropdown.
- **Use Hint**: Click **Hint** to reveal one correct segment.
- **Check**: Validate your current loop.
- **New Game**: Start a fresh puzzle anytime.
- **Switch Language/Theme**: Use header controls.

### Screenshots
- Elegant header with size, language & theme selectors  
- Scalable graphics scene with smooth dot hover effects  
- Persian RTL interface with full translation  
- Dark theme with glowing blue lines  
- Victory message with completion time  
- 15×15 large grid with adaptive spacing  

### Technical Highlights
- **QGraphicsView Architecture**: Smooth rendering of dots, lines, and numbers.
- **Custom QGraphicsItems**:
  - `DotItem`: Hover effects and connections
  - `LineItem`: Clickable, dynamic positioning
  - `CellItem`: Clue number display
- **Real-Time Line Updates**: Lines auto-adjust when dots move.
- **Backtracking-Ready Solver** (placeholder): Foundation for future AI solving.
- **Cross-Platform**: Runs flawlessly on Windows, macOS, and Linux.

### Contributing
Fork and enhance: implement full solver, add undo/redo, loop validation, sound effects, or export to image. Pull requests welcome!

### License
MIT License – Free for personal, educational, and commercial use.

---

## فارسی

### بررسی اجمالی
**اسلیترلینک – نسخه حرفه‌ای** یک پیاده‌سازی مدرن و زیبا از بازی پازل کلاسیک *اسلیترلینک* (حلقه دور) است. با استفاده از **پایتون** و **PyQt6** ساخته شده و دارای رابط گرافیکی مبتنی بر `QGraphicsView`، رسم خطوط لحظه‌ای، تولید هوشمند پازل، پشتیبانی چندزبانه و تم‌های پویا است — تجربه‌ای درجه یک برای علاقه‌مندان به پازل‌های منطقی.

### ویژگی‌های کلیدی
- **سیستم نقطه و خط تعاملی**: کلیک بین نقاط برای رسم یا پاک کردن بخش‌های حلقه.
- **اندازه‌های پویا**: پازل‌های ۵×۵، ۷×۷، ۱۰×۱۰ و ۱۵×۱۵ با مقیاس‌پذیری خودکار.
- **تولیدکننده هوشمند پازل**: قرار دادن تصادفی سرنخ‌ها (۰–۳) با حلقه‌های معتبر.
- **بازخورد بصری**:
  - **خط آبی** → فعال
  - **خط خاکستری** → غیرفعال
  - **خط قرمز** → اشتباه (در صورت نامعتبر)
  - **خط سبز** → راهنمایی
- **آمار لحظه‌ای**:
  - تایمر (دقیقه:ثانیه)
  - شمارنده اشتباهات
  - نوار پیشرفت نرم
- **سیستم راهنمایی**: نمایش یک خط صحیح.
- **بررسی پیشرفت**: اعتبارسنجی حلقه فعلی.
- **رابط چندزبانه**: پشتیبانی کامل از **انگلیسی**، **فارسی (راست‌چین)**، **چینی** و **روسی**.
- **۵ تم خیره‌کننده**:
  - پیش‌فرض ویندوز
  - روشن
  - تاریک
  - آبی
  - قرمز
- **پشتیبانی راست‌چین**: جهت‌گیری خودکار برای فارسی.
- **جشن پیروزی**: نمایش زمان تکمیل پس از حل.

### پیش‌نیازها
- پایتون ۳.۸ یا بالاتر
- PyQt6

### نصب
۱. پایتون را نصب کنید.
۲. وابستگی را نصب کنید:
   ```bash
   pip install PyQt6
   ```
۳. بازی را اجرا کنید:
   ```bash
   python slitherlink.py
   ```

### نحوه استفاده
- **رسم حلقه**: روی هر خط بین دو نقطه کلیک کنید تا فعال/غیرفعال شود.
- **انتخاب اندازه**: از ۵×۵ تا ۱۵×۱۵ از طریق منوی کشویی.
- **دریافت راهنمایی**: روی **راهنمایی** کلیک کنید.
- **بررسی**: حلقه فعلی را اعتبارسنجی کنید.
- **بازی جدید**: هر زمان پازل تازه شروع کنید.
- **تغییر زبان/تم**: از کنترل‌های هدر استفاده کنید.

### تصاویر
- هدر زیبا با انتخابگر اندازه، زبان و تم  
- صحنه گرافیکی مقیاس‌پذیر با افکت هاور نقطه  
- رابط فارسی راست‌چین با ترجمه کامل  
- تم تاریک با خطوط آبی درخشان  
- پیام پیروزی با زمان تکمیل  
- شبکه بزرگ ۱۵×۱۵ با فاصله‌گذاری تطبیقی  

### نکات فنی
- **معماری QGraphicsView**: رندر روان نقاط، خطوط و اعداد.
- **QGraphicsItemهای سفارشی**:
  - `DotItem`: افکت هاور و اتصالات
  - `LineItem`: قابل کلیک، موقعیت‌یابی پویا
  - `CellItem`: نمایش عدد سرنخ
- **به‌روزرسانی خطوط لحظه‌ای**: خطوط با حرکت نقاط تنظیم می‌شوند.
- **حل‌کننده آماده بازگشت** (جایگزین): پایه‌ای برای حل هوش مصنوعی آینده.
- **چندپلتفرمی**: اجرا بی‌نقص روی ویندوز، مک و لینوکس.

### مشارکت
فورک کنید و بهبود دهید: پیاده‌سازی حل‌کننده کامل، بازگشت/جلو، اعتبارسنجی حلقه، افکت صوتی یا خروجی تصویر. Pull requestها خوش‌آمد!

### مجوز
مجوز MIT – آزاد برای استفاده شخصی، آموزشی و تجاری.

---

## 中文

### 概述
**蛇环谜题 – 专业版** 是一款优雅现代的桌面 *Slitherlink*（环线谜题）游戏，使用 **Python** 和 **PyQt6** 构建。采用 `QGraphicsView` 图形界面、实时线段绘制、智能谜题生成、多语言支持和动态主题，为逻辑谜题爱好者提供顶级体验。

### 主要功能
- **点线交互系统**：点击两点间绘制或删除环路线段。
- **动态网格尺寸**：支持 5×5、7×7、10×10、15×15 自适应缩放。
- **智能谜题生成**：随机放置线索（0–3），保证唯一可解。
- **视觉反馈**：
  - **蓝色线** → 激活
  - **灰色线** → 未激活
  - **红色线** → 错误
  - **绿色线** → 提示
- **实时统计**：
  - 计śla器 (分:秒)
  - 错误计数
  - 平滑进度条
- **提示系统**：一键显示一条正确线段。
- **检查进度**：验证当前环路状态。
- **多语言界面**：完全支持 **英语**、**波斯语（RTL）**、**中文** 和 **俄语**。
- **5 种惊艳主题**：
  - Windows 默认
  - 明亮
  - 暗黑
  - 蓝色
  - 红色
- **RTL 布局支持**：波斯语自动右到左。
- **胜利庆祝**：完成时显示用时。

### 要求
- Python 3.8+
- PyQt6

### 安装
1. 确保已安装 Python。
2. 安装依赖：
   ```bash
   pip install PyQt6
   ```
3. 运行游戏：
   ```bash
   python slitherlink.py
   ```

### 使用方法
- **绘制环路**：点击任意两点间的线段切换状态。
- **选择尺寸**：通过下拉菜单选择 5×5 至 15×15。
- **使用提示**：点击 **提示** 显示正确线段。
- **检查**：验证当前环路。
- **新游戏**：随时开始新谜题。
- **切换语言/主题**：使用顶部控件。

### 截图
- 优雅顶部栏含尺寸、语言和主题选择器  
- 可缩放图形场景，点悬停发光效果  
- 波斯语 RTL 界面，完整翻译  
- 暗黑主题，蓝色线条发光  
- 胜利提示，显示完成时间  
- 15×15 大网格，智能间距  

### 技术亮点
- **QGraphicsView 架构**：流畅渲染点、线和数字。
- **自定义图形项**：
  - `DotItem`：悬停效果与连接
  - `LineItem`：可点击，动态定位
  - `CellItem`：线索数字显示
- **实时线段更新**：线随点移动自动调整。
- **回溯求解器框架**：为未来 AI 求解奠基。
- **跨平台**：完美运行于 Windows、macOS 和 Linux。

### 贡献
Fork 并改进：实现完整求解器、撤销重做、环路验证、音效或导出图片。欢迎 Pull Request！

### 许可证
MIT 许可证 – 免费用于个人、教育和商业用途。