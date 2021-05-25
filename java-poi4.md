# 设置单元格格式
poi4填入数据是不需要先设置格式的。以下是 开始>数字>设置单元格格式的内容,一般情况不用用到。
## 日期
```java	
    XSSFCellStyle dateStyle = workbook.createCellStyle();
    XSSFDataFormat dataFormat2 = workbook.createDataFormat();
    dateStyle.setDataFormat(dataFormat2.getFormat("yyyy/m/d"));
    firstRow.createCell(i).setCellStyle(dateStyle);
```
导出结果 wps显示自定义(yyyy/m/d),office(2010)显示日期(2001/3/14)
## 常规
不设置即为常规
## 文本
```java
    //文本
    XSSFCellStyle textStyle= workbook.createCellStyle();
    XSSFDataFormat dataFormat4 = workbook.createDataFormat();
    textStyle.setDataFormat(dataFormat4.getFormat("@"));
    firstRow.createCell(i).setCellStyle(textStyle);
```
导出结果 wps,office(2010)显示文本
## 数字,整数

```java
    XSSFCellStyle numStyle = workbook.createCellStyle();
    XSSFDataFormat dataFormat5 = workbook.createDataFormat();
    numStyle.setDataFormat(dataFormat5.getFormat("0_ "));
    firstRow.createCell(i).setCellStyle(numStyle);
    firstRow.getCell(i).setCellType(CellType.NUMERIC);
```
导出结果 wps,office(2010)显示数值 (小数位数0,负数-1234)  
说明:.setCellType(CellType.NUMERIC)是必须的,"0_ "中_后面有一个空格,这个是在(另存为xml的)xml里找到的格式。
# 单元格添加批注
参考：https://stackoverflow.com/questions/44491860/how-to-add-comment-by-apache-poi?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa

实际参考：https://www.cnblogs.com/longronglang/p/13594025.html
```java
	// 前四个参数是坐标点,后四个参数是编辑和显示批注时的大小.
	XSSFComment comment = p.createCellComment(new XSSFClientAnchor(0, 0, 0, 0, (short) 3, 3, (short) 5, 6));
	// 输入批注信息
	comment.setString(new XSSFRichTextString("批注文字"));
	// 添加作者,选中B5单元格,看状态栏
	comment.setAuthor("批注作者如Administrator");
	// 将批注添加到单元格对象中
	row.getCell(0).setCellComment(comment);
```