1. Create Bucket
2. set Bucket policy
https://awspolicygen.s3.amazonaws.com/policygen.html 
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicRead",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject",
                "s3:GetObjectVersion"
            ],
            "Resource": "arn:aws:s3:::screp/*"
        }
    ]
}

```
Better allow only for logged user only.
3. CORS setting
```
[
    {
        "AllowedHeaders": [
            "*"
        ],
        "AllowedMethods": [
            "GET",
            "HEAD",
            "POST",
            "PUT"
        ],
        "AllowedOrigins": [
            "*"
        ],
        "ExposeHeaders": []
    }
]


```
For heroku
https://devcenter.heroku.com/articles/s3
