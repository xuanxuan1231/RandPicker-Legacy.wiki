> 这只是一个临时解决方案。后期你可以在设置中直接导入

## 先决条件
1. 一个包含学生信息的 Excel 表格文件
2. Python 3.12.6 [国内镜像加速下载](https://mirrors.huaweicloud.com/python/3.12.6/)
3. 本项目源码

## 准备表格
请确保你的表格有以下几列，且第一行的内容是以下所示的内容：

列|第一行
-|-
学号|id
姓名|name
权重|weight
是否启用|active

⚠️请注意	“是否启用”一列的内容必须是 `TRUE` 或 `FALSE`  
💡提示	Microsoft Excel 的“快速填充”功能可以帮您快速填充重复的内容（如权重、是否启用）

## 进入控制台
到放有源码的文件夹处，在地址栏输入 `python.exe`。如果不出意外的话，您会看到类似以下界面：

<img width="573" alt="image" src="https://github.com/user-attachments/assets/053eec8e-75e2-43f0-8fbf-95507b071735" />

⚠️注意 您的与我的一定不是完全一样的。您只需要确认 Python 版本就好。

## 转换
输入以下内容：
```python
import conf
data = conf.excel2json('./example.xlsx') # 把 ./example.xlsx 改成你的表格文件路径。这个路径可以使用 Ctrl + Shift + C 快速复制
conf.write_conf(data)
```
如果此时文件夹下的 students.json 的修改时间显示为刚刚的时间，说明转换成功。  
接下来，您可以把它复制到在 Release 下载的并解压缩的文件夹中。如果有提示您是否替换文件，请您点击“替换”。
