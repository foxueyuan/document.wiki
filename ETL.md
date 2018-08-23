## https://www.npmjs.com/package/elasticdump

### dump:

* elasticdump --limit 1000 --input=http://localhost:9200/fo-qa-index/test-type --output=./data/qa.json  --type=data

* elasticdump --limit 1000 --input=http://localhost:9200/fo-law-index/test-type --output=./data/law.json  --type=data

* elasticdump --limit 1000 --input=http://localhost:9200/fo-topic-index/test-type --output=./data/topic.json  --type=data


### inject:

* elasticdump --limit 1000 --output=http://localhost:9200/tt-fo-index/qa --input=./data/qa.json  --type=data

* elasticdump --limit 1000 --output=http://localhost:9200/tt-fo-index/kg --input=./data/law.json  --type=data

* elasticdump --limit 1000 --output=http://localhost:9200/tt-fo-index/topic --input=./data/topic.json  --type=data