### Running with watch
``cargo watch -q -c -w src/ -x run``

### cURL API

#### Register

```shell
curl --location 'http://localhost:3000/api/register' \
--header 'Content-Type: application/json' \
--data-raw '{
"name": "Faizal Nur Rozi",
"email": "faizalnurrozi@gmail.com",
"password": "admin123"
}'
````

#### Login

```shell
curl --location 'http://localhost:3000/api/login' \
--header 'Content-Type: application/json' \
--data-raw '{
"email": "faizalnurrozi@gmail.com",
"password": "admin123"
}'
```

#### User List

```shell
curl --location --request GET 'http://localhost:3000/api/users' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImV4cCI6MTc2ODE0ODQ5M30.Ropa7dQF_fdBmSjlg053Vxn-n-qr6JRCs0vgkJUqBnU' \
--header 'Content-Type: application/json' \
--data-raw '{
"email": "faizalnurrozi@gmail.com",
"password": "admin123"
}'
```

#### User Create

```shell
curl --location 'http://localhost:3000/api/users' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImV4cCI6MTc2ODQwODkzOH0.VmRMIBE5iCRJ0ualnfTuQaHITFJAsDWtpN6ouGb2tGY' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Sanada Aulia Fanani",
    "email": "sanada@gmail.com",
    "password": "admin123"
}'
```

#### User Detail

```shell
curl --location --request GET 'http://localhost:3000/api/users/2' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImV4cCI6MTc2ODQwODkzOH0.VmRMIBE5iCRJ0ualnfTuQaHITFJAsDWtpN6ouGb2tGY' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "faizalnurrozi@gmail.com",
    "password": "admin123"
}'
```

#### User Update

```shell
curl --location --request PUT 'http://localhost:3000/api/users/1' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImV4cCI6MTc2ODQwODkzOH0.VmRMIBE5iCRJ0ualnfTuQaHITFJAsDWtpN6ouGb2tGY' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Faizal Nur Rozi (updated)",
    "email": "faizalnurrozi@gmail.com",
    "password": "admin123"
}'
```

#### User Delete

```shell
curl --location --request DELETE 'http://localhost:3000/api/users/2' \
--header 'Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImV4cCI6MTc2ODQwODkzOH0.VmRMIBE5iCRJ0ualnfTuQaHITFJAsDWtpN6ouGb2tGY' \
--header 'Content-Type: application/json'
```