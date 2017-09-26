```json
{
	"port": 8080,
	"esHost": "localhost:9200", /** host name with port - to ElasticSearch instance, the defaults are set up for docker instance provided */
	"esIndexes": [
		"vue_storefront_catalog" /** here we have index name in elastic search */
	],
	"esUser": "",
	"esPassword": "",
	"bodyLimit": "100kb",
	"corsHeaders": [
		"Link"
	],
	"kue": {},

	"magento2": {
		"url": "http://magento2.demo-1.xyz.com", /** this url is used for API calls for posting the orders to Magento2 */
		"imgUrl": "http://some-test-magento-site.com/media/catalog/product", /** this url is used as a base url for downloading the images */
		"magentoUserName": "",
		"magentoUserPassword": "",
		"httpUserName": "",
		"httpUserPassword": ""
	},
	"imageable": {
		"namespace": "",
		"maxListeners": 512,
		"imageSizeLimit": 1024,
		"timeouts": {
		  "convert": 5000,
		  "identify": 100,
		  "download": 1000
		},
		"whitelist": {
			"allowedHosts": [".*divante.pl"],
			"trustedHosts": [".*divante.pl"]
		},
		"keepDownloads": true,
		"maxDownloadCacheSize": 1000,
		"tmpPathRoot": "/tmp" 
	}
}
```
