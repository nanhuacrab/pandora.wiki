# 需求
[PANDORA - 需求详细说明](https://www.jianshu.com/p/0c5e26c8a939)

# ES 版本
6.8.5

# mapping
```
PUT /pandora
{
  "mappings": {
    "_doc": {
      "properties": {
        "city": {
          "type": "keyword"
        },
        "vendor": {
          "type": "keyword"
        },
        "vehicle": {
          "type": "keyword"
        }
      }
    }
  }
}
```

# 数据准备
|id|城市(city)|供应商(vendor)|车型(vehicle)|
| ---- | ---- | ---- | ---- |
|1|上海|滴滴|      |
|2|上海|      |经济型|
|3|上海|      |      |
|4|北京|滴滴|经济型，豪华型|
|5|北京|      |      |
|6||滴滴|      |
## Bulk 方式
```
PUT pandora/_bulk
{"index":{"_index":"pandora","_type":"_doc","_id":"1"}}
{"city":["上海"],"vendor":["滴滴"],"vehicle":[""]}
{"index":{"_index":"pandora","_type":"_doc","_id":"2"}}
{"city":["上海"],"vendor":[""],"vehicle":["经济型"]}
{"index":{"_index":"pandora","_type":"_doc","_id":"3"}}
{"city":["上海"],"vendor":[""],"vehicle":[""]}
{"index":{"_index":"pandora","_type":"_doc","_id":"4"}}
{"city":["北京"],"vendor":["滴滴"],"vehicle":["经济型","豪华型"]}
{"index":{"_index":"pandora","_type":"_doc","_id":"5"}}
{"city":["北京"],"vendor":[""],"vehicle":[""]}
{"index":{"_index":"pandora","_type":"_doc","_id":"6"}}
{"city":[""],"vendor":["滴滴"],"vehicle":[""]}
```
## PUT 方式
```
PUT /pandora/_doc/1
{
 "city": ["上海"],
 "vendor": ["滴滴"],
 "vehicle": [""]
}
PUT /pandora/_doc/2
{
 "city": ["上海"],
 "vendor": [""],
 "vehicle": ["经济型"]
}
PUT /pandora/_doc/3
{
 "city": ["上海"],
 "vendor": [""],
 "vehicle": [""]
}
PUT /pandora/_doc/4
{
 "city": ["北京"],
 "vendor": ["滴滴"],
 "vehicle": ["经济型","豪华型"]
}
PUT /pandora/_doc/5
{
 "city": ["北京"],
 "vendor": [""],
 "vehicle": [""]
}
PUT /pandora/_doc/6
{
 "city": [""],
 "vendor": ["滴滴"],
 "vehicle": [""]
}
```
# 查询
|查询条件-城市(city)|查询条件-供应商(vendor)|查询条件-车型(vehicle)|
| ---- | ---- | ---- |
|杭州|首约|经济型|
|杭州|滴滴|经济型|
|上海|滴滴|商务型|
|北京|滴滴|商务型|

## 杭州|首约|经济型
```
GET /pandora/_doc/_search
{
  "explain": true, 
  "query": {
    "bool": {
      "must": [
        {
          "bool": {
            "should": [
              {
                "term": {
                  "city": {
                    "value": "杭州",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "city": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        },
        {
          "bool": {
            "should": [
              {
                "term": {
                  "vendor": {
                    "value": "首约",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "vendor": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        },
        {
          "bool": {
            "should": [
              {
                "term": {
                  "vehicle": {
                    "value": "经济型",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "vehicle": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

## 杭州|滴滴|经济型
```
GET /pandora/_doc/_search
{
  "explain": true, 
  "query": {
    "bool": {
      "must": [
        {
          "bool": {
            "should": [
              {
                "term": {
                  "city": {
                    "value": "杭州",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "city": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        },
        {
          "bool": {
            "should": [
              {
                "term": {
                  "vendor": {
                    "value": "滴滴",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "vendor": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        },
        {
          "bool": {
            "should": [
              {
                "term": {
                  "vehicle": {
                    "value": "经济型",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "vehicle": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

## 上海|滴滴|商务型
```
GET /pandora/_doc/_search
{
  "explain": true, 
  "query": {
    "bool": {
      "must": [
        {
          "bool": {
            "should": [
              {
                "term": {
                  "city": {
                    "value": "上海",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "city": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        },
        {
          "bool": {
            "should": [
              {
                "term": {
                  "vendor": {
                    "value": "滴滴",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "vendor": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        },
        {
          "bool": {
            "should": [
              {
                "term": {
                  "vehicle": {
                    "value": "商务型",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "vehicle": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```

## 北京|滴滴|商务型
```
GET /pandora/_doc/_search
{
  "explain": true, 
  "query": {
    "bool": {
      "must": [
        {
          "bool": {
            "should": [
              {
                "term": {
                  "city": {
                    "value": "北京",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "city": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        },
        {
          "bool": {
            "should": [
              {
                "term": {
                  "vendor": {
                    "value": "滴滴",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "vendor": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        },
        {
          "bool": {
            "should": [
              {
                "term": {
                  "vehicle": {
                    "value": "商务型",
                    "boost": 1
                  }
                }
              },
              {
                "term": {
                  "vehicle": {
                    "value": "",
                    "boost": 0
                  }
                }
              }
            ]
          }
        }
      ]
    }
  }
}
```
