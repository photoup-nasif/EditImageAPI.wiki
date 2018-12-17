### Authentication

- Third party clients are provided Public Key and Secret Key
- The API client must provide PU-API-Public-Key in the header (The Key here is the Public key)
- The API client must provide PU-API-Timestamp in the header
- The API client must provide PU-API-Signature in the header
 - The signature is made by hashing components concatenated by a dash (-) with hmac sha256
   - The signature components are: Public Key and timestamp

```
        protected function connectToPhotoUp($method, $url , $data = array()) {
            $timestamp = time();
            $path = parse_url($url, PHP_URL_PATH);
            $method = strtoupper($method);

            $signature_components = array(PUBLIC_KEY, $timestamp);
            $signature = hash_hmac("sha256", implode("\n", $signature_components), SECRET_KEY);

            $headers = array(
                "PU-API-Public-Key: ".PUBLIC_KEY,
                "PU-API-Timestamp: ".$timestamp,
                "PU-API-Signature: ".$signature,
                "Content-Type: application/json"
            );
            $ch = curl_init();

            curl_setopt($ch, CURLOPT_URL, $url);
            curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);
            curl_setopt($ch, CURLOPT_CUSTOMREQUEST, $method);
            curl_setopt($ch, CURLOPT_RETURNTRANSFER, TRUE);
            curl_setopt($ch, CURLOPT_HEADER, FALSE);

            if(!empty($data)) {
                curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($data));
            }

            $response = curl_exec($ch);
            //do more stuff
        }
```