### Parameter Objects

- images - list/hash of images and all its+- necessary data needed for editing
```
"images": {
        [
                {
                        "image_name": "IMG123.dng", //required
                        "image_url": "http://example.com/theimageurl", //required
                        "image_id": 77466, //required unique identifier from third party
                        "image_note":"make this extra shiny",//optional
                        "image_grouping_type": "Masking", //possible values are 'Hdr','Masking','Blending','Panoramic'//required if multi exposure. Must not be set if image is single exposures
                        "image_other_exposures": [//other exposures is required if grouping_type
                                {
                                        "image_name": "IMG124.dng", //required
                                        "image_url":"http://example.com/theimageurl", //required
                                        "image_id": 77467//required unique identifier from third party
                                },
                                {
                                        "image_name": "IMG125.dng", //required
                                        "image_url":"http://example.com/theimageurl", //required
                                        "image_id": 77468//required unique identifier from third party
                                }
                        ],
                        "image_addons": {
                                "hdr_window_mask": true,//optional false by default, and addon_hdr is only available if grouping type is Hdr
                                "flash_shadow_removal": false,//optional false by default
                                "lawn_enhancement": false,//optional false by default
                                "advance_object_removal": true,//optional false by default
                                "lawn_creation": false,//optional false by default
                                "day_to_dusk": false,//optional false by default
                                "premium_object_removal": false,//optional false by default
                        }
                },
                {
                        "image_name": "IMG126.dng", //required
                        "image_url": "http://thirdparty.com/theimageurl", //required
                        "image_id": 77467, //required unique identifier from third party
                        "image_note":"make grass green",//optional
                        "image_addons": { "lawn_enhancement": true }
                },
                {
                        "image_name": "IMG127.dng", //required
                        "image_id": 77468, //required unique identifier from third party
                        "image_url": "http://thirdparty.com/theimageurl", //required
                }
        ]
}
```


- revision_data - list/hash of image ids and its revision comment
```
"revision_data": {
        [
                {
                        "image_id": 77467, //required
                        "image_comment": "Kindly remove the wires"//required
                },
                {
                        "image_id": 77468,
                        "image_comment": "Too dark. Please brighten up."
                }
        ]
}
```


- attachment_data - list/hash of attachment images used for editing
```
"attachment_data": {
        "attachment_comment": "Please  use the fire.jpg in the fireplace(s) and the other image as reference to the general indoor white balance.",
        "attachment_images": [
          {attachment_name: "fire.png", "attachment_url": "https://thirdparty.com/the_attachment_url_1"}, 
          {attachment_name: "IMG789.dng", "attachment_url": "https://thirdparty.com/the_attachment_url_2"}
        ]
}
```


- Post data example for /home/1/failedDelivery
```
{"errors": "Cannot download Image(s)", "image_ids":[12345,1234]}
```