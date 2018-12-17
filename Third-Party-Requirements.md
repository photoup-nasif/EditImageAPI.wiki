### Third Party Requirements

he endpoints below are requirement endpoint for the third party. PhotoUp will send the notifications/data to the third party when necessary.

The third party will share the same PUBLIC and SECRET keys, such that the third party can implement the same authentication checking. see [Authentication](#authentication)

| Short name | Endpoint | Data from PhotoUp | Description |
|-|-|-|-|
| upload home success | PUT /home/12345/upload_success | ```{"delivery_time":"2018-06-20 04:32:54", "credit_cost":45.75, "deliverable_images": 14}```|  When third party adds home via POST /home PhotoUp will either send a success or failed home upload. |
| upload home fails | PUT /home/12345/upload_failed | ```{"errors" : "Image IMG_123 cannot be downloaded." "image_ids":[1234,5678]}```.| |
| PhotoUp delivery | POST /home/1234/submit | see code below | PhotoUp will send the edited version of images in a given home. May contain data only from revisions if the home is under a revision. In case of failed initial delivery, PhotoUp will fix the issue and will request the same endpoint with the same data for another attempt. |


```
// hash data for /home/1234/submit
{
        "image_output" : [
                {
                        "image_id": 754869,
                        "image_url": "https://www.photoup.net/the_image_url"
                },
                {
                        "image_id": 754870,
                        "image_url": "https://www.photoup.net/the_image_url"
                },
                {
                        "image_id": 754871,
                        "image_url": "https://www.photoup.net/the_image_url"
                },
                {
                        "image_id": 754872,
                        "image_url": "https://www.photoup.net/the_image_url"
                }
        ]
```

Third party responses can be:
```
{"message": "success"}//200 OK
```
```
{"errors": "Posted Format Error"}// status 4xx
``