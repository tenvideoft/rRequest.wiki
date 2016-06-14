#date

date模块提供日期处理相关的功能

* date.format(date, format, patternMap)

####date.format(date, format, patternMap)
可根据传入的format，将日期格式化成特定的格式
######参数描述：
date -> String|Integer|Date 待格式化的日期，支持可被Date对象识别的字符串格式（YYYY/MM/DD）、毫秒时间戳、Date对象

format -> String 日期格式，内含格式特征字符，如果不传则取默认的Y-m-d H:i:s

patternMap -> Object 对象key为特征字符, value为格式化函数