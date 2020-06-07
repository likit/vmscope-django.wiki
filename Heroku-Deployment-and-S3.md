# Setup S3 and Django-Storages

Don't forget to unblock public access of the bucket.

# Settings

* AWS_SECRET_ACCESS_KEY = os.environ.get('AWS_SECRET_ACCESS_KEY')
* AWS_ACCESS_KEY_ID = os.environ.get('AWS_ACCESS_KEY_ID')
* AWS_STORAGE_BUCKET_NAME = os.environ.get('AWS_STORAGE_BUCKET_NAME')
* AWS_S3_CUSTOM_DOMAIN = f'{AWS_STORAGE_BUCKET_NAME}.s3.amazonaws.com'
* AWS_S3_OBJECT_PARAMETERS = {'CacheControl': 'max-age=86400'}
* AWS_LOCATION = 'static'
* STATIC_URL = f'https://{AWS_S3_CUSTOM_DOMAIN}/{AWS_LOCATION}/'
* STATICFILES_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'
* DEFAULT_FILE_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'

STATICFILES_DIRS = (os.path.join(BASE_DIR, 'static'),)

__Note that static files are cached up to 24 hours. Any change will not take effect until the file is recached.__