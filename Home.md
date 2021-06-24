# Configurar Infraestrutura

---

## Servidores EC2 - Amazon Linux 2


### Preparar a instância

> sudo yum update && sudo yum upgrade

#### - Instalar plugin adicionais

> sudo yum install -y git htop unzip certbot python2-certbot-nginx polkit mailx

#### - Adicionar repositório amazon

> amazon-linux-extras install epel

#### - Lista de Versões do PHP

> amazon-linux-extras | grep php

#### - Ativar uma versão do PHP

> amazon-linux-extras enable php7.3

#### - Lista de Versões do Nginx

> amazon-linux-extras list | grep nginx

#### - Ativar uma versão do Nginx

> amazon-linux-extras enable nginx1

---

## Instalar PHP


```shell

sudo yum clean metadata

sudo yum install php php-{pear,cli,fpm,pdo,cgi,common,bcmath,curl,soap,mbstring,gd,opcache,mysqlnd,gettext,bcmath,json,xml,intl,zip,redis}

service php-fpm start
service php-fpm status

php -v

# Auto start depos de reboot
sudo chkconfig php-fpm on

```

---

## Instalar Nginx


```shell

sudo yum clean metadata

sudo yum -y install nginx

service nginx start
service nginx status

nginx -v

# Auto start depos de reboot
sudo chkconfig nginx on

```

---

## Instalar Composer


```shell

cd ~
curl -sS https://getcomposer.org/installer | sudo php
mv composer.phar /usr/local/bin/composer
ln -s /usr/local/bin/composer /usr/bin/composer

```

---

## Instalar NodeJs


```shell

sudo yum -y install gcc-c++ make
curl --silent --location https://rpm.nodesource.com/setup_14.x | bash -

sudo yum -y install nodejs

node -v

```

---

## Clonar o Projeto


```shell

# Gerar uma chave SSH dentro da instância
mkdir ~/.ssh

ssh-keygen -t rsa -b 4096 -C "joao.pinheiro@squadra.com.br"

# Copiar chave e adicionar nas permissoes do Github, aba Settings/Deploy Keys
cat ~/.ssh/id_rsa.pub

# Clonar o projeto via ssh
cd /var/www

git clone git@github.com:justdigital/educardio-backoffice.git educardio

git checkout Homolog

```

---

## Alterar as permissões


```shell

# Aletrar permissão para nginx no php-fpm
sudo nano /etc/php-fpm.d/www.conf

user = emsuser
group = emsuser

sudo service php-fpm restart

chown -R emsuser:emsuser /var/lib/php/*

# Adicionar usuário ao grupo nginx
sudo groupadd nginx
sudo usermod -a -G nginx emsuser
sudo usermod -a -G emsuser nginx
exit
groups

sudo chown -R emsuser:emsuser .git/objects

# Aletrar permissão na pasta do projeto
chown -R emsuser:emsuser /var/www

chmod -R 755 /var/www/educardio
chmod -R 777 /var/www/educardio/var/*
chmod -R 775 /var/www/educardio/public

cd /var/www/educardio/public/imagens/
mkdir beneficios modulos patologias propagandas representatives trilhas

rm -rf beneficios/* modulos/* patologias/* propagandas/* representatives/* trilhas/*

chmod -R 777 /var/www/educardio/public/audios
chmod -R 777 /var/www/educardio/public/bundles
chmod -R 777 /var/www/educardio/public/imagens/*

chmod -R 777 /var/www/educardio/tmp
chmod -R 777 /var/www/educardio/var/cache
chmod -R 666 /var/www/educardio/var/log/*

```

---

## Criar arquivo de configuração do ssl letsencrypt para o projeto
- Neste ponto vamos criar um arquivo de verificação do manual do letsencrypt.
- Informaremos aqui qual o códido de validação para criar ou renovar o certificado.

```shell


cd /etc/nginx
mkdir global
cd global
mkdir server
cd server

sudo nano /etc/nginx/global/server/letsencrypt.conf

location ~ "^/\.well-known/acme-challenge/(.*)$" {
    default_type text/plain;
    return 200 "$1.bpK30XYezn3XBZxCedCyuHkIJvspGmpJ0Sw1TpWBU_8";
}

```

---

## Criar arquivo de configuração do nginx para o projeto


```shell

cd /etc/nginx/conf.d/

sudo nano educardio.conf

# Redirect http to https
server {
    listen 80;
    listen [::]:80;
    server_name app-medicoexponencial.ems.com.br www.app-medicoexponencial.ems.com.br;
    
    include global/server/letsencrypt.conf;
    
    return 301 https://app-medicoexponencial.ems.com.br$request_uri;
}

# Redirect www to non-www
server {
    listen 443;
    listen [::]:443;
    server_name www.app-medicoexponencial.ems.com.br;
    
    include global/server/letsencrypt.conf;
    
    ssl_certificate /etc/letsencrypt/live/app-medicoexponencial.ems.com.br/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app-medicoexponencial.ems.com.br/privkey.pem;
    
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
    
    return 301 https://app-medicoexponencial.ems.com.br$request_uri;
}

server {

    listen 443 ssl http2 default_server;
    listen [::]:443 ssl http2 default_server ipv6only=on;

    ssl_certificate /etc/letsencrypt/live/app-medicoexponencial.ems.com.br/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app-medicoexponencial.ems.com.br/privkey.pem;
    
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
        
    server_name app-medicoexponencial.ems.com.br;
    
    root /var/www/educardio/public;
    
    index index.php index.html index.htm;
 
    client_max_body_size 101M;
    
    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
        try_files $uri =404;
        
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        include fastcgi_params;
        
        fastcgi_pass php-fpm;
        fastcgi_index index.php;
        
        # fastcgi_param APP_ENV prod;
        # fastcgi_param APP_SECRET <app-secret-id>;
        # fastcgi_param DATABASE_URL "mysql://db_user:db_pass@host:3306/db_name";

        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;
        
        fastcgi_buffers 16 128k;
        fastcgi_buffer_size 128k;
        #fixes timeouts
        fastcgi_read_timeout 600;
    }
    

    location ~ /\. {
        deny all;
    }

    location = /favicon.ico { 
        log_not_found off; 
        access_log off; 
    }

    location = /robots.txt { 
        log_not_found off; 
        access_log off; 
        allow all; 
    }

    location ~* \.(css|gif|ico|jpeg|jpg|js|png)$ {
        expires max;
        log_not_found off;
    }

    error_log /var/log/nginx/educardio.error.log;
    access_log /var/log/nginx/educardio.access.log;
}

```

---

# INSTALAR Let’s Encrypt

```shell
service nginx stop

sudo yum update && sudo yum upgrade

sudo yum install certbot python2-certbot-nginx
```

## GERAR CERTIFICADOS

- CERTIFIQUE-SE QUE OS DOMINIOS ESTEJAM MAPEADOS VIA DNS

> sudo certbot --nginx -d hmg-medicoexponencial.ems.com.br -d www.hmg-medicoexponencial.ems.com.br -m joao.pinheiro@squadra.com.br

> sudo certbot --nginx -d app-medicoexponencial.ems.com.br -d www.app-medicoexponencial.ems.com.br -m joao.pinheiro@squadra.com.br 

> sudo certbot --nginx -d hmg.minhabexiga.com.br -d www.hmg.minhabexiga.com.br -m joao.pinheiro@squadra.com.br

> sudo certbot --nginx -d minhabexiga.com.br -d minhabexiga.com.br -m joao.pinheiro@squadra.com.br

[X] - BASE EDUCARDIO HMG

[X] - BASE EDUCARDIO PROD

[X] - BASE MICCIONAL HMG

[X] - BASE MICCIONAL PROD

### LISTAR CERTIFICADOS

> sudo certbot certificates

### REMOVER UM CERTIFICADO

> sudo certbot delete --cert-name minhabexiga.com.br

### RENOVAÇÃO AUTOMÁTICA DOS CERTIFICADOS/UPDATE DO Let’s Encrypt

> nano /etc/cron.monthly/letsencrypt-renew

```shell
#!/bin/sh
# Renew letsencypt SSL certs
# ./letsencrypt-renew

if certbot renew > /var/log/letsencrypt/renew.log 2>&1 ; then
   nginx -s reload
fi
exit
```

> sudo chmod +x /etc/cron.monthly/letsencrypt-renew

### TESTAR RENOVAÇÃO AUTOMATICA

> sudo certbot renew --dry-run

### RENOVAR CERTIFICADOS

> sudo certbot renew

### TESTAR CERTIFICADO

https://www.ssllabs.com/ssltest

---

## ALTERAR CONFIGURAÇÕES DO PHP.ini

> sudo nano /etc/php.ini

```shell
memory_limit = 256M
upload_max_filesize = 30M
post_max_size = 100M
max_execution_time = 300
max_input_vars = 5000
expose_php = Off

php -i | grep memory_limit

```

> sudo service php-fpm restart

---

## GERAR CHAVES JWT

- Usar a senha quem esta no .env (bc68f93f286c2a8ef7399e5812af4e16)

```shell
mkdir -p config/jwt
openssl genpkey -out config/jwt/private.pem -aes256 -algorithm rsa -pkeyopt rsa_keygen_bits:4096
openssl pkey -in config/jwt/private.pem -out config/jwt/public.pem -pubout

```

---

# GERAR CHAVES PARA NOVOS PEDIDOS DE ADFS

```shell
- https://www.lightsaml.com/LightSAML-Core/Cookbook/How-to-generate-key-pair/

cd adfs

openssl req \
   -new \
   -x509 \
   -days 3650 \
   -nodes \
   -sha256 \
   -out saml-prod.crt \
   -keyout saml-prod.pem \
   -subj "/C=BR/ST=Sao Paulo/L=Sao Paulo/O=EMS/OU=TI/CN=minhabexiga.com.br/emailAddress=contato@justdigital.com.br"

```

### RECURAR DADOS DA CHAVE CRIADA - APENAS PARA CONFERÊNCIA

```php

use \LightSaml\Credential\X509Certificate;

$certificate = X509Certificate::fromFile($__adfs.'/saml-prod.crt');

echo $certificate->getInfo();

echo date('d/m/Y', $certificate->getInfo()['validTo_time_t']);
```

### EXEMPLO DE ARQUIVO XML DE NOVO PEDIDO ADFS

```xml
<?xml version="1.0"?>
<EntityDescriptor xmlns="urn:oasis:names:tc:SAML:2.0:metadata" entityID="https://app-medicoexponencial.ems.com.br">
  <SPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <KeyDescriptor use="encryption">
      <ds:KeyInfo xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
        <ds:X509Data>
          <ds:X509Certificate>MIIDyjCCArICCQCCxp0vCo//CzANBgkqhkiG9w0BAQsFADCBpjELMAkGA1UEBhMC
            QlIxEjAQBgNVBAgMCVNhbyBQYXVsbzESMBAGA1UEBwwJU2FvIFBhdWxvMQwwCgYD
            VQQKDANFTVMxCzAJBgNVBAsMAlRJMSkwJwYDVQQDDCBhcHAtbWVkaWNvZXhwb25l
            bmNpYWwuZW1zLmNvbS5icjEpMCcGCSqGSIb3DQEJARYaY29udGF0b0BqdXN0ZGln
            aXRhbC5jb20uYnIwHhcNMjEwNjA0MTg0NDM2WhcNMzEwNjAyMTg0NDM2WjCBpjEL
            MAkGA1UEBhMCQlIxEjAQBgNVBAgMCVNhbyBQYXVsbzESMBAGA1UEBwwJU2FvIFBh
            dWxvMQwwCgYDVQQKDANFTVMxCzAJBgNVBAsMAlRJMSkwJwYDVQQDDCBhcHAtbWVk
            aWNvZXhwb25lbmNpYWwuZW1zLmNvbS5icjEpMCcGCSqGSIb3DQEJARYaY29udGF0
            b0BqdXN0ZGlnaXRhbC5jb20uYnIwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEK
            AoIBAQC1GnE/ggrdJ7NLa9NW32juE08c2lpjHmWyLg4UvUSW2b9kvGq2SlQnpDbd
            BT43O4jblIBTSxxH3GLaf1LdUrbIloDPiRPcOm/OHLHT/axfM163I+K9pn/81yXE
            mbZSY5rnS45bto24lD95ljEnYcU+PClJ2VdrBTtGjy1qKV8rkkA4DowSZrZlNFU/
            /EYFySUISuFPtExiwzsgwu2NIJ7m2S9UNdkfqUNsWb5KDlc7AyWL5OR8Ifh12oDi
            BCGHNoZ7KD7iDwVaCsLGuG5kZPLPN/1/4KlLW6Uxe9KjPinVjtLNvUgfLJsj5YiJ
            A79MvOqxq1xD+fxiJYmdB39L8CD5AgMBAAEwDQYJKoZIhvcNAQELBQADggEBAJPn
            AYamj7mQiL2QtiN0FhqR2uJeel+6QCWJr1Reekm3rFDblwsCJHDUgoWcy04Rg799
            TyF8MSDz7IlGufnEmAlvsE/opspGQ6+lq5zmLRhtZuwrWLK6vvybNXjz7A4GgatD
            d/r5L7Y3T2Yqat0vnQ1E01x2QJ4iWEusr7UgyJ76Th9epaIP7lix+mw2N0KNWVh3
            UiCklSQXiPI18mCuOoWEI7NOg4fEPKc/QsQBq1WIAKYM1nuwDJGE+NWk089GssAN
            oHwNTFAEv6mTERIZ3QjnTpHo3Qz9GQ97iwXAYTA2LumvEjiprjkVx4wgIy1tmygH
            RJ6qfoEFfdjgxaIe0M0=</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
    </KeyDescriptor>
    <KeyDescriptor use="signing">
      <ds:KeyInfo xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
        <ds:X509Data>
          <ds:X509Certificate>MIIDyjCCArICCQCCxp0vCo//CzANBgkqhkiG9w0BAQsFADCBpjELMAkGA1UEBhMC
            QlIxEjAQBgNVBAgMCVNhbyBQYXVsbzESMBAGA1UEBwwJU2FvIFBhdWxvMQwwCgYD
            VQQKDANFTVMxCzAJBgNVBAsMAlRJMSkwJwYDVQQDDCBhcHAtbWVkaWNvZXhwb25l
            bmNpYWwuZW1zLmNvbS5icjEpMCcGCSqGSIb3DQEJARYaY29udGF0b0BqdXN0ZGln
            aXRhbC5jb20uYnIwHhcNMjEwNjA0MTg0NDM2WhcNMzEwNjAyMTg0NDM2WjCBpjEL
            MAkGA1UEBhMCQlIxEjAQBgNVBAgMCVNhbyBQYXVsbzESMBAGA1UEBwwJU2FvIFBh
            dWxvMQwwCgYDVQQKDANFTVMxCzAJBgNVBAsMAlRJMSkwJwYDVQQDDCBhcHAtbWVk
            aWNvZXhwb25lbmNpYWwuZW1zLmNvbS5icjEpMCcGCSqGSIb3DQEJARYaY29udGF0
            b0BqdXN0ZGlnaXRhbC5jb20uYnIwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEK
            AoIBAQC1GnE/ggrdJ7NLa9NW32juE08c2lpjHmWyLg4UvUSW2b9kvGq2SlQnpDbd
            BT43O4jblIBTSxxH3GLaf1LdUrbIloDPiRPcOm/OHLHT/axfM163I+K9pn/81yXE
            mbZSY5rnS45bto24lD95ljEnYcU+PClJ2VdrBTtGjy1qKV8rkkA4DowSZrZlNFU/
            /EYFySUISuFPtExiwzsgwu2NIJ7m2S9UNdkfqUNsWb5KDlc7AyWL5OR8Ifh12oDi
            BCGHNoZ7KD7iDwVaCsLGuG5kZPLPN/1/4KlLW6Uxe9KjPinVjtLNvUgfLJsj5YiJ
            A79MvOqxq1xD+fxiJYmdB39L8CD5AgMBAAEwDQYJKoZIhvcNAQELBQADggEBAJPn
            AYamj7mQiL2QtiN0FhqR2uJeel+6QCWJr1Reekm3rFDblwsCJHDUgoWcy04Rg799
            TyF8MSDz7IlGufnEmAlvsE/opspGQ6+lq5zmLRhtZuwrWLK6vvybNXjz7A4GgatD
            d/r5L7Y3T2Yqat0vnQ1E01x2QJ4iWEusr7UgyJ76Th9epaIP7lix+mw2N0KNWVh3
            UiCklSQXiPI18mCuOoWEI7NOg4fEPKc/QsQBq1WIAKYM1nuwDJGE+NWk089GssAN
            oHwNTFAEv6mTERIZ3QjnTpHo3Qz9GQ97iwXAYTA2LumvEjiprjkVx4wgIy1tmygH
            RJ6qfoEFfdjgxaIe0M0=</ds:X509Certificate>
        </ds:X509Data>
      </ds:KeyInfo>
    </KeyDescriptor>
    <SingleLogoutService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect" Location="https://app-medicoexponencial.ems.com.br/saml/logout"/>
    <SingleLogoutService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST" Location="https://app-medicoexponencial.ems.com.br/saml/logout"/>
    <AssertionConsumerService index="0" isDefault="false" Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST" Location="https://app-medicoexponencial.ems.com.br/saml/login_check"/>
  </SPSSODescriptor>
</EntityDescriptor>

```


---

# TESTAR LOGINS DO VUC

### BASE VUC EDUCARDIO TEST
> curl -X POST -H "Content-Type: application/json" https://gdu-backend-qa2.gruponc.net.br/api/app/login -d '{"name":"EDUCARDIO","password":"123456789"}'

### BASE VUC EDUCARDIO PROD
> curl -X POST -H "Content-Type: application/json" https://vuc.gruponc.net.br/api/app/login -d '{"name":"EDUCARDIO","password":"ax3013Vl@"}'

### BASE VUC MICCIONAL PROD
> curl -X POST -H "Content-Type: application/json" https://vuc.gruponc.net.br/api/app/login -d '{"name":"MINHA_BEXIGA","password":"Cc12#16oL"}'

### BASE VUC EDUCARDIO HMG
> curl -X POST -H "Content-Type: application/json" https://vuc-qa.gruponc.net.br/api/app/login -d '{"name":"EDUCARDIO","password":"123456789"}'

### BASE VUC MICCIONAL HMG
> curl -X POST -H "Content-Type: application/json" https://vuc-qa.gruponc.net.br/api/app/login -d '{"name":"MINHA_BEXIGA","password":"123456789"}'

### BASE EFETIVIDADE GDU PROD
> curl -X POST -H "Content-Type: application/json" https://app-backend-efetividade.gruponc.net.br/api/auth/login -d '{"login":"EDUCARDIO","password":"60919018a4187"}'



