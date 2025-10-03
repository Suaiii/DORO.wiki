# Markdown 语法规范与常用技巧速查手册

Markdown 是一种轻量级标记语言，它允许人们使用易读易写的纯文本格式编写文档，然后转换成结构化的 HTML 页面。它的语法简洁直观，广泛应用于编写 README 文件、技术文档、博客文章和论坛评论。

---

## 目录
1.  [标题 (Headings)](#标题-headings)
2.  [段落与换行 (Paragraphs and Line Breaks)](#段落与换行-paragraphs-and-line-breaks)
3.  [强调 (Emphasis)](#强调-emphasis)
4.  [引用 (Blockquotes)](#引用-blockquotes)
5.  [列表 (Lists)](#列表-lists)
6.  [代码 (Code)](#代码-code)
7.  [水平分割线 (Horizontal Rules)](#水平分割线-horizontal-rules)
8.  [链接 (Links)](#链接-links)
9.  [图片 (Images)](#图片-images)
10. [表格 (Tables)](#表格-tables)
11. [任务列表 (Task Lists)](#任务列表-task-lists)

---

### 标题 (Headings)
使用 `#` 号来定义标题，`#` 的数量代表标题的级别。一级标题有一个 `#`，六级标题有六个 `######`。

**Markdown 语法：**
```markdown
# 这是一级标题
## 这是二级标题
### 这是三级标题
#### 这是四级标题
##### 这是五级标题
###### 这是六级标题
```

**渲染效果：**
# 这是一级标题
## 这是二级标题
### 这是三级标题
#### 这是四级标题
##### 这是五级标题
###### 这是六级标题

---

### 段落与换行 (Paragraphs and Line Breaks)
一个段落是由一个或多个连续的文本行组成。若要创建一个新的段落，只需在两段之间留一个空行即可。

如果想在段落内强制换行 (line break)，可以在一行的末尾输入两个或更多的空格，然后回车。或者直接使用 HTML 的 `<br>` 标签。

**Markdown 语法：**
```markdown
这是第一个段落。

这是第二个段落。

这是第一行，我在末尾加了两个空格。  
这是第二行。

这是第三行，我用了br标签。<br>这是第四行。
```

**渲染效果：**
这是第一个段落。

这是第二个段落。

这是第一行，我在末尾加了两个空格。  
这是第二行。

这是第三行，我用了br标签。<br>这是第四行。

---

### 强调 (Emphasis)
Markdown 使用星号 `*` 和下划线 `_` 来标记需要强调的词语。

**Markdown 语法：**
```markdown
*这是斜体文字*
_这也是斜体文字_

**这是粗体文字**
__这也是粗体文字__

***这是加粗并倾斜的文字***
___这也是加粗并倾斜的文字___

~~这是带删除线的文字~~
```

**渲染效果：**
*这是斜体文字*
_这也是斜体文字_

**这是粗体文字**
__这也是粗体文字__

***这是加粗并倾斜的文字***
___这也是加粗并倾斜的文字___

~~这是带删除线的文字~~

---

### 引用 (Blockquotes)
在段落前添加 `>` 符号，即可创建引用块。引用可以嵌套，也可以包含其他 Markdown 元素。

**Markdown 语法：**
```markdown
> 这是一个引用块。
>
> > 这是一个嵌套的引用块。
>
> #### 引用块中的标题
> - 引用块中的列表项 1
> - 引用块中的列表项 2
```

**渲染效果：**
> 这是一个引用块。
>
> > 这是一个嵌套的引用块。
>
> #### 引用块中的标题
> - 引用块中的列表项 1
> - 引用块中的列表项 2

---

### 列表 (Lists)

#### 无序列表 (Unordered Lists)
使用星号 `*`、加号 `+` 或减号 `-` 来创建无序列表。嵌套列表只需在子列表项前添加缩进（通常是两个或四个空格）。

**Markdown 语法：**
```markdown
- 列表项 A
- 列表项 B
  - 子列表项 B1
  - 子列表项 B2
- 列表项 C
```

**渲染效果：**
- 列表项 A
- 列表项 B
  - 子列表项 B1
  - 子列表项 B2
- 列表项 C

#### 有序列表 (Ordered Lists)
使用数字加英文句点 `.` 来创建有序列表。

**Markdown 语法：**
```markdown
1. 第一项
2. 第二项
3. 第三项
   1. 第三项的子项 1
   2. 第三项的子项 2
```

**渲染效果：**
1. 第一项
2. 第二项
3. 第三项
   1. 第三项的子项 1
   2. 第三项的子项 2

---

### 代码 (Code)

#### 行内代码 (Inline Code)
使用反引号 `` ` `` 包裹一小段代码。

**Markdown 语法：**
```markdown
在 JavaScript 中，可以使用 `console.log()` 函数来打印信息。
```

**渲染效果：**
在 JavaScript 中，可以使用 `console.log()` 函数来打印信息。

#### 代码块 (Code Blocks)
使用三个反引号 ` ``` ` 包裹一段代码。强烈建议在开头的 ` ``` ` 后面注明代码的语言，以实现语法高亮。

**Markdown 语法：**

**渲染效果：**
```python
def hello_world():
    print("Hello, Python!")

hello_world()
```

```javascript
function greet() {
    console.log('Hello, JavaScript!');
}

greet();
```

```bash
#!/bin/bash
echo "Hello, Bash!"
```

---

### 水平分割线 (Horizontal Rules)
在一行中使用三个或更多的星号 `*`、减号 `-` 或下划线 `_` 来创建水平分割线。

**Markdown 语法：**
```markdown
---
***
___
```

**渲染效果：**
---
***
___

---

### 链接 (Links)

**Markdown 语法：**
```markdown
[这是一个行内链接](https://www.google.com "谷歌搜索")

你也可以使用引用式链接，方便在文中多次引用。
[GitHub][1] 是一个代码托管平台。

[1]: [https://www.github.com](https://www.github.com)
```

**渲染效果：**
[这是一个行内链接](https://www.google.com "谷歌搜索")

你也可以使用引用式链接，方便在文中多次引用。
[GitHub][1] 是一个代码托管平台。

[1]: https://www.github.com

---

### 图片 (Images)
插入图片的语法与链接非常相似，只是在前面多一个感叹号 `!`。

**Markdown 语法：**
```markdown
![GitHub Octocat](https://github.githubassets.com/images/modules/logos_page/Octocat.png "GitHub 的吉祥物")
```

**渲染效果：**
![GitHub Octocat](https://github.githubassets.com/images/modules/logos_page/Octocat.png "GitHub 的吉祥物")

---

### 表格 (Tables)
使用管道符 `|` 来分隔不同的单元格，使用连字符 `-` 来分隔表头和表体。通过在连字符行中使用冒号 `:` 可以控制列的对齐方式。

**Markdown 语法：**
```markdown
| 左对齐 | 居中对齐 | 右对齐 |
| :--- | :---: | ---: |
| Cell 1 | Cell 2 | Cell 3 |
| Cell 4 | Cell 5 | Cell 6 |
```

**渲染效果：**
| 左对齐 | 居中对齐 | 右对齐 |
| :--- | :---: | ---: |
| Cell 1 | Cell 2 | Cell 3 |
| Cell 4 | Cell 5 | Cell 6 |

---

### 任务列表 (Task Lists)
这是 GitHub Flavored Markdown (GFM) 的一个扩展功能，在 Issues 和 Pull Requests 中非常有用。

**Markdown 语法：**
```markdown
- [x] 完成第一章学习
- [x] 完成第二章学习
- [ ] 开始第三章学习
```

**渲染效果：**
- [x] 完成第一章学习
- [x] 完成第二章学习
- [ ] 开始第三章学习