# Post 
 - Upload data to cloud and be saved. Try on post man

API: `https://ocsc-web-tms.herokuapp.com/syncs`
```
{
	"sync": {
		"branch": "mirasol",
		"sync_in": {
			"0": {
				"model_name": "Company",
				"records": {
					"0": { 
						"id": "CO17-0000008",
						"name": "Accenture"
					}
				}
			}
		}
	}
}
```

# Get 
 - Fetch records from cloud. Try on post man
 - Only 1 parameter `model_name=`

sample fetching Company model

API: `https://ocsc-web-tms.herokuapp.com/syncs?model_name=Company`