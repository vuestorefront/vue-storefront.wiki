## vue-storefront-api
```json
{
	"port": 8080,
	"esHost": "localhost:9200",
	"esIndexes": [
		"vue_storefront_catalog"
	],
	"objHashSecret": "__SECRET_CHANGE_ME__",
	"tax": {
		"defaultCountry": "PL",
		"defaultRegion": "",
		"calculateServerSide": false
	  },  
	"esUser": "",
	"esPassword": "",
	"bodyLimit": "100kb",
	"corsHeaders": [
		"Link"
	],
	"kue": {},

	"platform": "magento2",
	"registeredExtensions": ["mailchimp-subscribe"],

	"extensions": {
		"mailchimp": {
			"listId": "e06875a7e1",
			"apiKey": "a9a3318ea7d30f5c5596bd4a78ae0985-us3",
			"apiUrl": "https://us3.api.mailchimp.com/3.0"
		}
	},
	
	"magento2": {
		"url": "http://magento2.demo-1.xyz.com",
		"imgUrl": "http://localhost:8080/media/catalog/product",
		"magentoUserName": "",
		"magentoUserPassword": "",
		"httpUserName": "",
		"httpUserPassword": "",
		"api": {
			"url": "http://demo-magento2.vuestorefront.io/rest",
			"consumerKey": "byv3730rhoulpopcq64don8ukb8lf2gq",
			"consumerSecret": "u9q4fcobv7vfx9td80oupa6uhexc27rb",
			"accessToken": "040xx3qy7s0j28o3q0exrfop579cy20m",
			"accessTokenSecret": "7qunl3p505rubmr7u1ijt7odyialnih9"		
		}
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
			"allowedHosts": [".*divante.pl", ".*vuestorefront.io"],
			"trustedHosts": [".*divante.pl", ".*vuestorefront.io"]
		},
		"keepDownloads": true,
		"maxDownloadCacheSize": 1000,
		"tmpPathRoot": "/tmp" 
	}
}
```

## vue-storefront

```json
{
    "elasticsearch": {
      "httpAuth": "",
      "host": "localhost:8080/api/catalog",
      "index": "vue_storefront_catalog"
    },
    "cart": {
      "synchronize": true,
      "create_endpoint": "http://localhost:8080/api/cart/create?token={{token}}",
      "updateitem_endpoint": "http://localhost:8080/api/cart/update?token={{token}}&cartId={{cartId}}",
      "deleteitem_endpoint": "http://localhost:8080/api/cart/delete?token={{token}}&cartId={{cartId}}",
      "pull_endpoint": "http://localhost:8080/api/cart/pull?token={{token}}&cartId={{cartId}}"
    },
    "orders": {
      "endpoint": "http://localhost:8080/api/order"
    },
    "users": {
      "endpoint": "http://localhost:8080/api/user"
    },
    "stock": {
      "endpoint": "http://localhost:8080/api/stock"
    },
    "images": {
      "baseUrl": "https://demo.vuestorefront.io/img/"
    },
    "install": {
      "is_local_backend": true,
      "backend_dir": "../vue-storefront-api"
    },
    "demomode": true,
    "tax": {
      "defaultCountry": "PL",
      "defaultRegion": "",
      "calculateServerSide": false
    },  
    "i18n": {
      "defaultCountry": "US",
      "defaultLanguage": "EN"
    },
    "mailchimp": {
      "endpoint": "http://localhost:8080/api/ext/mailchimp-subscribe/subscribe"
    },
    "registeredExtensions": ["custom_extension", "mailchimp-subscribe"]
 }
```