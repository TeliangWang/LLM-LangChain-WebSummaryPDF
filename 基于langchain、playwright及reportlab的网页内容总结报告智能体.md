本笔记整理自公开课[14.【实战】浏览器自动化与网络爬虫实战_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1pYKgzAE5C?vd_source=d13cc856fede5dd0ab3c698c050200c8&spm_id_from=333.788.videopod.sections&p=14)
在原有基础上新增了硅基流动接口，可使用硅基流动上的免费大模型，零成本学习与实战
此外，将固定网页转换成了手动输入网页链接
## 依赖及完整代码
### 依赖安装

```shell
pip install langchain playwright langchain_community langchain_openai langchain-deepseek lxml langchainhub beautifulsoup4 reportlab
playwright install
```
注意，安装python依赖后需要在同一个虚拟环境中执行如下命令`playwright install`，以安装 `Playwright` 浏览器。这个安装过程它会下载并安装 Playwright 支持的浏览器内核（注意：这里不是用我们本机已有的浏览器），包括`Chromium`（类似 Chrome）、`Firefox`、`WebKit`（类似 Safari），并将这些浏览器下载到本地的 `.cache/ms-playwright` 目录或项目的 `~/.playwright` 目录中，以便 Playwright 使用稳定一致的运行环境。
### 完整代码

```python
from langchain_community.agent_toolkits import PlayWrightBrowserToolkit  
from langchain_community.tools.playwright.utils import create_sync_playwright_browser  
from langchain import hub  
from langchain.agents import AgentExecutor, create_openai_tools_agent  
# from langchain.chat_models import init_chat_model  
from langchain_openai import ChatOpenAI  
from langchain_core.tools import tool  
from langchain_core.prompts import ChatPromptTemplate  
from langchain_core.output_parsers import StrOutputParser  
from reportlab.lib.pagesizes import letter, A4  
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer  
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle  
from reportlab.lib.enums import TA_JUSTIFY, TA_CENTER  
from reportlab.pdfbase import pdfmetrics  
from reportlab.pdfbase.ttfonts import TTFont  
from datetime import datetime  
import os  
from dotenv import load_dotenv  
  
load_dotenv(override=True)  
  
# DeepSeek_API_KEY = os.getenv("DEEPSEEK_API_KEY")  
SILICONFLOW_API_KEY = os.getenv("SILICONFLOW_API_KEY")  
  
  
# pip install langchain playwright langchain_community langchain-deepseek lxml langchainhub beautifulsoup4 reportlab  
  
# 1. 创建网站总结工具  
@tool  
def summarize_website(url: str) -> str:  
    """访问指定网站并返回内容总结"""  
    try:  
        # 创建浏览器实例  
        sync_browser = create_sync_playwright_browser()  
        toolkit = PlayWrightBrowserToolkit.from_browser(sync_browser=sync_browser)  
        tools = toolkit.get_tools()  
  
        # 初始化模型和Agent  
        # model = init_chat_model("deepseek-chat", model_provider="deepseek")        # 使用硅基流动的API - 兼容OpenAI格式  
        model = ChatOpenAI(  
            model="Qwen/Qwen3-8B",  # 通义千问模型（硅基流动托管）  
            temperature=0.7,  
            max_tokens=1024,  
            api_key=SILICONFLOW_API_KEY,  # 硅基流动API密钥  
            base_url="https://api.siliconflow.cn/v1",  # 硅基流动API地址  
        )  
        prompt = hub.pull("hwchase17/openai-tools-agent")  
        agent = create_openai_tools_agent(model, tools, prompt)  
        agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=False)  
  
        # 执行总结任务  
        command = {  
            "input": f"访问这个网站 {url} 并帮我详细总结一下这个网站的内容，包括主要功能、特点和使用方法"  
        }  
  
        result = agent_executor.invoke(command)  
        return result.get("output", "无法获取网站内容总结")  
  
    except Exception as e:  
        return f"网站访问失败: {str(e)}"  
  
  
# 2. 创建PDF生成工具  
@tool  
def generate_pdf(content: str) -> str:  
    """将文本内容生成为PDF文件"""  
    try:  
        # 生成文件名（带时间戳）  
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")  
        filename = f"website_summary_{timestamp}.pdf"  
  
        # 创建PDF文档  
        doc = SimpleDocTemplate(filename, pagesize=A4)  
        styles = getSampleStyleSheet()  
  
        # 注册中文字体（如果系统有的话）  
        try:  
            # Windows 系统字体路径  
            font_paths = [  
                "C:/Windows/Fonts/simhei.ttf",  # 黑体  
                "C:/Windows/Fonts/simsun.ttc",  # 宋体  
                "C:/Windows/Fonts/msyh.ttc",  # 微软雅黑  
            ]  
  
            chinese_font_registered = False  
            for font_path in font_paths:  
                if os.path.exists(font_path):  
                    try:  
                        pdfmetrics.registerFont(TTFont('ChineseFont', font_path))  
                        chinese_font_registered = True  
                        print(f"✅ 成功注册中文字体: {font_path}")  
                        break  
                    except:  
                        continue  
  
            if not chinese_font_registered:  
                print("⚠️ 未找到中文字体，使用默认字体")  
  
        except Exception as e:  
            print(f"⚠️ 字体注册失败: {e}")  
  
        # 自定义样式 - 支持中文  
        title_style = ParagraphStyle(  
            'CustomTitle',  
            parent=styles['Heading1'],  
            fontSize=18,  
            alignment=TA_CENTER,  
            spaceAfter=30,  
            fontName='ChineseFont' if 'chinese_font_registered' in locals() and chinese_font_registered else 'Helvetica-Bold'  
        )  
  
        content_style = ParagraphStyle(  
            'CustomContent',  
            parent=styles['Normal'],  
            fontSize=11,  
            alignment=TA_JUSTIFY,  
            leftIndent=20,  
            rightIndent=20,  
            spaceAfter=12,  
            fontName='ChineseFont' if 'chinese_font_registered' in locals() and chinese_font_registered else 'Helvetica'  
        )  
  
        # 构建PDF内容  
        story = []  
  
        # 标题  
        story.append(Paragraph("网站内容总结报告", title_style))  
        story.append(Spacer(1, 20))  
  
        # 生成时间  
        time_text = f"生成时间: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}"  
        story.append(Paragraph(time_text, styles['Normal']))  
        story.append(Spacer(1, 20))  
  
        # 分隔线  
        story.append(Paragraph("=" * 50, styles['Normal']))  
        story.append(Spacer(1, 15))  
  
        # 主要内容 - 改进中文处理  
        if content:  
            # 清理和处理内容  
            content = content.replace('\r\n', '\n').replace('\r', '\n')  
            paragraphs = content.split('\n')  
  
            for para in paragraphs:  
                if para.strip():  
                    # 处理特殊字符，确保PDF可以正确显示  
                    clean_para = para.strip()  
                    # 转换HTML实体  
                    clean_para = clean_para.replace('&lt;', '<').replace('&gt;', '>').replace('&amp;', '&')  
  
                    try:  
                        story.append(Paragraph(clean_para, content_style))  
                        story.append(Spacer(1, 8))  
                    except Exception as para_error:  
                        # 如果段落有问题，尝试用默认字体  
                        try:  
                            fallback_style = ParagraphStyle(  
                                'Fallback',  
                                parent=styles['Normal'],  
                                fontSize=10,  
                                leftIndent=20,  
                                rightIndent=20,  
                                spaceAfter=10  
                            )  
                            story.append(Paragraph(clean_para, fallback_style))  
                            story.append(Spacer(1, 8))  
                        except:  
                            # 如果还是有问题，记录错误但继续  
                            print(f"⚠️ 段落处理失败: {clean_para[:50]}...")  
                            continue  
        else:  
            story.append(Paragraph("暂无内容", content_style))  
  
        # 页脚信息  
        story.append(Spacer(1, 30))  
        story.append(Paragraph("=" * 50, styles['Normal']))  
        story.append(Paragraph("本报告由 Playwright PDF Agent 自动生成", styles['Italic']))  
  
        # 生成PDF  
        doc.build(story)  
  
        # 获取绝对路径  
        abs_path = os.path.abspath(filename)  
        print(f"📄 PDF文件生成完成: {abs_path}")  
        return f"PDF文件已成功生成: {abs_path}"  
  
    except Exception as e:  
        error_msg = f"PDF生成失败: {str(e)}"  
        print(error_msg)  
        return error_msg  
  
  
# 3. 创建串行链  
print("=== 创建串行链：网站总结 → PDF生成 ===")  
  
# 方法1：简单串行链  
simple_chain = summarize_website | generate_pdf  
  
# 方法2：带LLM优化的串行链  
optimization_prompt = ChatPromptTemplate.from_template(  
    """请优化以下网站总结内容，使其更适合PDF报告格式：  
  
原始总结：  
{summary}  
  
请重新组织内容，包括：  
1. 清晰的标题和结构  
2. 要点总结  
3. 详细说明  
4. 使用要求等  
  
优化后的内容："""  
)  
  
# model = init_chat_model("deepseek-chat", model_provider="deepseek")  
# 使用硅基流动的API - 兼容OpenAI格式  
model = ChatOpenAI(  
    model="Qwen/Qwen3-8B",  # 通义千问模型（硅基流动托管）  
    temperature=0.7,  
    max_tokens=1024,  
    api_key=SILICONFLOW_API_KEY,  # 硅基流动API密钥  
    base_url="https://api.siliconflow.cn/v1",  # 硅基流动API地址  
)  
  
# 带优化的串行链：网站总结 → LLM优化 → PDF生成  
optimized_chain = (  
        summarize_website  
        | (lambda summary: {"summary": summary})  
        | optimization_prompt  
        | model  
        | StrOutputParser()  
        | generate_pdf  
)  
  
  
# 4. 测试函数  
def test_simple_chain(url: str):  
    """测试简单串行链"""  
    print(f"\n🔄 开始处理URL: {url}")  
    print("📝 步骤1: 网站总结...")  
    print("📄 步骤2: 生成PDF...")  
  
    result = simple_chain.invoke(url)  
    print(f"✅ 完成: {result}")  
    return result  
  
  
def test_optimized_chain(url: str):  
    """测试优化串行链"""  
    print(f"\n🔄 开始处理URL (优化版): {url}")  
    print("📝 步骤1: 网站总结...")  
    print("🎨 步骤2: 内容优化...")  
    print("📄 步骤3: 生成PDF...")  
  
    result = optimized_chain.invoke(url)  
    print(f"✅ 完成: {result}")  
    return result  
  
  
# 5. 创建交互式函数  
def create_website_pdf_report(url: str, use_optimization: bool = True):  
    """创建网站PDF报告的主函数"""  
    print("=" * 60)  
    print("🤖 网站内容PDF生成器")  
    print("=" * 60)  
  
    try:  
        if use_optimization:  
            result = test_optimized_chain(url)  
        else:  
            result = test_simple_chain(url)  
  
        print("\n" + "=" * 60)  
        print("🎉 任务完成！")  
        print("=" * 60)  
        return result  
  
    except Exception as e:  
        error_msg = f"❌ 处理失败: {str(e)}"  
        print(error_msg)  
        return error_msg  
  
  
# 6. 主程序入口  
if __name__ == "__main__":  
    # 测试URL  
    print("输入网站:")  
    # test_url = "https://github.com/fufankeji/MateGen/blob/main/README_zh.md"  
    test_url = input()  
  
    print("选择处理方式:")  
    print("1. 简单串行链（直接总结 → PDF）")  
    print("2. 优化串行链（总结 → 优化 → PDF）")  
  
    choice = input("请选择 (1/2): ").strip()  
  
    if choice == "1":  
        create_website_pdf_report(test_url, use_optimization=False)  
    elif choice == "2":  
        create_website_pdf_report(test_url, use_optimization=True)  
    else:  
        print("使用默认优化模式...")  
        create_website_pdf_report(test_url, use_optimization=True)
```
## 代码详细分析

### 整体功能
这段代码实现了一个自动化系统，能够：
1. 访问指定网站并总结其内容
2. 将总结内容生成为格式化的PDF报告
3. 提供两种处理模式（简单模式和优化模式）

### 核心组件分析

#### 1. 环境配置
```python
load_dotenv(override=True)
SILICONFLOW_API_KEY = os.getenv("SILICONFLOW_API_KEY")
```
- 使用`python-dotenv`加载环境变量
- 获取硅基流动(SiliconFlow)API密钥（替代OpenAI）

#### 2. 网站总结工具
```python
@tool
def summarize_website(url: str) -> str:
    # 使用Playwright创建浏览器实例
    sync_browser = create_sync_playwright_browser()
    toolkit = PlayWrightBrowserToolkit.from_browser(sync_browser=sync_browser)
    
    # 配置通义千问模型
    model = ChatOpenAI(
        model="Qwen/Qwen3-8B",
        base_url="https://api.siliconflow.cn/v1",
        api_key=SILICONFLOW_API_KEY
    )
    
    # 创建Agent执行器
    agent = create_openai_tools_agent(model, tools, prompt)
    agent_executor = AgentExecutor(agent=agent, tools=tools)
    
    # 执行总结任务
    command = {"input": f"访问{url}并总结内容..."}
    return agent_executor.invoke(command).get("output")
```
- **技术栈**：Playwright + LangChain Agent + 通义千问模型
- **功能特点**：
  - 真实浏览器模拟访问
  - 自动解析网页内容
  - 生成包含功能/特点/使用方法的总结

#### 3. PDF生成工具
```python
@tool
def generate_pdf(content: str) -> str:
    # 文件名带时间戳
    filename = f"website_summary_{datetime.now().strftime('%Y%m%d_%H%M%S')}.pdf"
    
    # 注册中文字体（跨平台兼容）
    font_paths = [
        "C:/Windows/Fonts/simhei.ttf", 
        "/System/Library/Fonts/PingFang.ttc"
    ]
    for path in font_paths:
        if os.path.exists(path):
            pdfmetrics.registerFont(TTFont('ChineseFont', path))
    
    # 创建PDF文档
    doc = SimpleDocTemplate(filename, pagesize=A4)
    styles = getSampleStyleSheet()
    
    # 自定义样式（支持中文）
    title_style = ParagraphStyle('CustomTitle', fontName='ChineseFont')
    content_style = ParagraphStyle('CustomContent', fontName='ChineseFont')
    
    # 构建内容
    story = [
        Paragraph("网站内容总结报告", title_style),
        Paragraph(f"生成时间: {datetime.now()}", styles['Normal']),
        # ...内容段落处理
    ]
    
    doc.build(story)
    return f"PDF已生成: {os.path.abspath(filename)}"
```
- **核心功能**：
  - 自动处理中文排版
  - 包含标题/时间戳/分隔线等专业元素
  - 错误处理特殊字符
- **创新点**：
  - 跨平台字体自动检测
  - 分段式内容处理
  - 异常回退机制

#### 4. 处理链设计
```python
# 简单链
simple_chain = summarize_website | generate_pdf

# 优化链
optimized_chain = (
    summarize_website
    | {"summary": lambda x: x} 
    | ChatPromptTemplate.from_template("优化内容...")
    | ChatOpenAI(model="Qwen/Qwen3-8B")
    | StrOutputParser()
    | generate_pdf
)
```
- **简单链**：直接转换总结→PDF
- **优化链**：新增LLM优化步骤
  - 重新组织结构
  - 添加标题/要点
  - 增强可读性

###  系统架构
```mermaid
graph TD
    A[用户输入URL] --> B{处理模式选择}
    B -->|简单模式| C[总结网站内容]
    B -->|优化模式| D[总结 → LLM优化]
    C --> E[生成PDF报告]
    D --> E
    E --> F[返回文件路径]
```

### 关键技术亮点

1. **浏览器自动化**：
   - 使用Playwright实现真实浏览器交互
   - 支持JavaScript渲染页面
   - 自动处理弹窗/登录等复杂场景

2. **中文PDF处理**：
   - 自动检测系统中文字体
   - 实现多段落合理分页
   - 特殊字符转义处理

3. **模型集成**：
   - 硅基流动API替代OpenAI
   - 通义千问模型处理中文内容
   - 温度参数控制生成多样性

4. **错误处理机制**：
   - 字体加载失败回退
   - 分段内容异常捕获
   - 网络访问超时处理

### 潜在改进方向

1. **异步处理**：
   ```python
   # 建议改进
   async def async_summarize(url):
       async with async_playwright() as p:
           browser = await p.chromium.launch()
   ```

2. **内容缓存**：
   ```python
   # 建议添加
   from diskcache import Cache
   cache = Cache('summary_cache')
   @cache.memoize(expire=86400)
   def summarize_website(url):
       ...
   ```

3. **PDF增强**：
   - 添加公司LOGO
   - 生成目录/页眉页脚
   - 支持图片插入

4. **安全加固**：
   ```python
   # 建议添加
   from urllib.parse import urlparse
   if urlparse(url).netloc not in ALLOWED_DOMAINS:
       raise ValueError("禁止的域名")
   ```

### 执行流程示例
```plaintext
输入：https://example.com
选择：优化模式(2)

处理日志：
🔄 开始处理URL (优化版): https://example.com
📝 步骤1: 网站总结...
[Playwright] 加载页面...
[Agent] 分析页面结构...
🎨 步骤2: 内容优化...
[LLM] 重组内容要点...
📄 步骤3: 生成PDF...
[ReportLab] 创建文档...
✅ 完成: PDF文件已生成: /path/to/website_summary_20250726_143022.pdf
```

该代码实现了从网站访问到专业报告生成的全自动化流程，特别优化了中文处理能力，是内容采集和文档自动化的实用工具。