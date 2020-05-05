# `GET query`
* get data from elasticsearch

## Body request
```json
{
	"index": "ckan*",
	"query": "cc:ss AND key:service_list"
}	
```
* index: index pattern
* query: Lucene Query

## Success Response
```json
{
	"success": true,
	"data": {
              total: 2,
              hits:[
                  {},
                  {} 
              ]  
        }
}
```

## Error Response
```json
{
	"success": false,
	"error": "can't execute"
}
```
