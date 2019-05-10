## URI Search

### List of things
```
curl http://localhost:9200/_cat
```

### List of indexes
```
curl 'http://localhost:9200/_cat/indices?v'
```

### Content of entire index
<pre>
curl 'http://localhost:9200/<i>index-name</i>/_search'
</pre>

### Match Prefix search
<pre>
curl -H 'Content-Type: application/json' -X POST -d '{"from":0,"size":100,"query":{"match_phrase_prefix":{"id":{"query":"<i>your-text-here</i>","slop":0,"max_expansions":50,"boost":1.0}}}}' 'http://localhost:9200/<i>index-name</i>/_search'
</pre>

### Extra url parameters
```
_search?typed_keys=true&ignore_unavailable=false&expand_wildcards=open&allow_no_indices=true&search_type=query_then_fetch&batched_reduce_size=512
```

## Links
* https://www.elastic.co/guide/en/elasticsearch/reference/6.4/search-uri-request.html
* https://www.elastic.co/guide/en/elasticsearch/client/java-rest/6.4/java-rest-high-query-builders.html
* https://www.elastic.co/guide/en/elasticsearch/client/java-rest/6.4/java-rest-high-search.html
* https://curl.haxx.se/docs/manpage.html
* https://stackoverflow.com/questions/23681478/multiple-wildcards-in-one-query-in-elasticsearch
* https://stackoverflow.com/questions/23036752/elasticsearch-using-wildcard-and-term-queries
