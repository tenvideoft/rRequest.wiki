#date

date模块提供日期处理相关的功能

* date.format(date, format, patternMap)

####date.format(date, format, patternMap)
可根据传入的format，将日期格式化成特定的格式
######参数描述：
* date -> String|Integer|Date 待格式化的日期，支持可被Date对象识别的字符串格式（YYYY/MM/DD）、毫秒时间戳、Date对象

* format -> String 日期格式，内含格式特征字符，如果不传则取默认的Y-m-d H:i:s
   
默认特征字符串说明：
 
Y: 四位数年份

m: 两位数的月份

d: 两位数的日期

H: 两位数的小时

i: 两位数的分钟

s: 两位数的秒数

* patternMap -> Object 自定义格式化函数。对象key为特征字符, value为格式化函数，格式化函数的参数为待格式化的日期对象

示例，返回星期几的三位英文缩写:

    {
        w: function(d) {
            return ['Sun', 'Mon', 'Tue', 'Wed', 'The', 'Fri', 'Sat'][d.getDay()];
        }
    }