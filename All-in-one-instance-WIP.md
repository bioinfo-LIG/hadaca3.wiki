 
All in one (AIO) platform means Codabench that is hosted with all components (Minio, Django, Postgre, Rabbit) on the same computer or VM. 
Beware that AIO instance is meant to be non-lasting and will not provide the same guarantee as the Codabench.org service.

# Usages of an all-in-one Codabench instance. 
There are several usages for an all in one instance 
* Have full right over the administration of the platform
* Ensure full power and security on all assets of the challenge : datasets, pages, codes, submissions...  
* Easy and quick to deploy, it should be easy to 


The main problem with having both the Django and Minio on the same VM is to get access to Minio without opening other ports than the usual 80 and 443 because the S3 API signature calculation algorithm does not support proxy schemes where you host the MinIO Server API such as example.net/s3/

The workaround proposed in this page is to set your Minio end point to your domain name and redirect both buckets request using Caddy. 

# Setup .env and Caddyfile of an AIO Codabench instance

First follow the wiki on how to install Codabench. 

In .env set our parameters such as : 
``` 
ALLOWED_HOSTS=example.fr
DOMAIN_NAME=https://example.fr
SITE_DOMAIN=example.fr
TLS_EMAIL=youremail@mailprovider.com
AWS_S3_ENDPOINT_URL=https://example.fr
```
Set the Caddyfile such as : 
```
(cors) {
	@origin header Origin {args.0}
	header @origin {
		Access-Control-Allow-Origin "{args.0}"
		Access-Control-Request-Method GET
	}
}

{$DOMAIN_NAME} {
    import cors {$DOMAIN_NAME}
    # HTTPS options:
    tls {$TLS_EMAIL}

    # Removing some headers for improved security:
    header {
        -Server
    }

    # Serves static files, should be the same as `STATIC_ROOT` setting:
    root * /var/www/django/
    file_server *

    # Serving dynamic requests:
    @dynamic {
        not path /static/* /media/* /{$AWS_STORAGE_BUCKET_NAME}* /{$AWS_STORAGE_PRIVATE_BUCKET_NAME}* /minio*
    }
    reverse_proxy @dynamic django:8000 

    @min_bucket {
      path /{$AWS_STORAGE_BUCKET_NAME}* /{$AWS_STORAGE_PRIVATE_BUCKET_NAME}*
    }
    reverse_proxy @min_bucket minio:{$MINIO_PORT}

    #Allows to use `.gz` files when available:
    encode gzip

    log {
        output stdout
    }    
}

```

## Create a superuser from the CLI 
Create a super user foo with the password bar
```
sudo docker compose exec django ./manage.py shell -c "from django.contrib.auth import get_user_model;UserModel = get_user_model(); user=UserModel.objects.create_user('foo', password='bar',email='1'); user.is_superuser = True ;  user.is_staff = True; user.save()" 
```

This superuser will be able to access the admin page "example.fr/admin" to create or activate account without webmail provided. 


# TODO 
There are several non-resolved problems : 
* Own legal right for your AIO instance. 
* Setup the mailing service to allow participants to create accounts. 




(This page was created without the use of IA)