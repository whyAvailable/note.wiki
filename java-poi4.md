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
