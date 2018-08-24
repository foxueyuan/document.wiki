## https://www.npmjs.com/package/elasticdump

### datamove
elasticdump --input=http://localhost:9200/fo-index --output=http://production:9200/fo-index --type=mapping

elasticdump --limit 1000 --input=http://localhost:9200/fo-index --output=http://production:9200/fo-index  --type=data

### dump:

* elasticdump --limit 1000 --input=http://localhost:9200/fo-index/qa --output=./data/qa.json  --type=data

* elasticdump --limit 1000 --input=http://localhost:9200/fo-index/kg --output=./data/kg.json  --type=data

* elasticdump --limit 1000 --input=http://localhost:9200/fo-index/topic --output=./data/topic.json  --type=data


### inject:

* elasticdump --limit 1000 --output=http://production:9200/fo-index/qa --input=./data/qa.json  --type=data

* elasticdump --limit 1000 --output=http://production:9200/fo-index/kg --input=./data/kg.json  --type=data

* elasticdump --limit 1000 --output=http://production:9200/fo-index/topic --input=./data/topic.json  --type=data