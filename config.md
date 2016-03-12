common.conf

```
[flask]
debug = True

[db]
uri = "postgresql+psycopg2://xxx:xxx@localhost:5432/xxx"
echo = True

[celery]
broker_url = "amqp://xxx:xxx@localhost:5672/xxx

[cache]
uri = "redis://localhost:6379/1"

[gcm]
api_key = "xxx"

[maintenance]
is_active = False
message = "서버 점검중입니다. ^_^ 죄송..."

[mandrill]
api_key = "xxx"

[find_password]
secret_key = "xxx"
hash_key = "xxx"
expires = 14

[email_validation]
secret_key = "xxx"
hash_key = "xxx"
expires = 7

[access_token]
secret_key = "xxx"
hash_key = "xxx"
expires = 90

[storage]
url = "https://object-storage.tyo1.conoha.io"
full_url = "https://object-storage.xxx.conoha.io/v1/xxx/{container}/{object_name}"
path = "/v1/xxx/"
auth_url = "https://identity.xxx.conoha.io/v2.0"
signed_url_key= "xxx"
user_name = "xxx"
auth_version = "2.0"
tenant_name = "xxx"
key = "xxx"
container = "xxx"

[crawler]
temp_path = "/tmp"
```

api.conf

```
[server]
url = "http://api.radiople.com"
```

web.conf

```
[server]
url = "http://radiople.com"
```

console.conf

```
[server]
url = "http://console.radiople.com"
```

image.conf

```
[server]
url = "http://image.radiople.com"

[upload]
max_size = 5242880
path = "/data/image/"
```