#url
url模块提供处理url相关的功能

* url.buildUrl(url, params, useEncode)

####url.buildUrl(url, params, useEncode)
可将传入的params转化为query string形式，并与url参数一同拼装成新的url，拼装时会自动过滤params中值为空字符的项
######参数说明
url -> String 待拼装的url,必需，如果不传或为空会throw Error

params -> Object 要拼装到query string中的参数，支持数组、对象的嵌套

useEncode -> Boolean 是否对params的值进行url encode


