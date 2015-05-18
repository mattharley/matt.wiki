# Docker and Elastic Search

## Getting the image
```
docker pull elasticsearch
```

## Starting the image
```
docker run -p 9200:9200 -p 9300:9300 elasticsearch
```

## Installing Marvel
```
docker exec [container] plugin -i elasticsearch/marvel/latest
```

## Config Files
```
docker exec [container] find / | grep yml
# ...
/etc/elasticsearch/elasticsearch.yml
/etc/elasticsearch/logging.yml
# ...
```