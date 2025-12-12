use mkcert to generate certs

admin
Admin@1234

| Field             | Value                  |
| ----------------- | ---------------------- |
| Database type     | **PostgreSQL**         |
| Database user     | `ncuser`               |
| Database password | `ncpass`               |
| Database name     | `nextcloud`            |
| Database host     | `db` (not `localhost`) |

HOST FILE LOCATION
C:\Windows\System32\drivers\etc\hosts


chown -R www-data:www-data /var/www/html/config
/var/www/html/config/config.php
'trusted_domains' =>
array (
  0 => 'localhost',
  1 => '192.168.0.12',     // LAN IP of your server
  2 => 'lap221-avinash-dev',   // Optional: hostname
  3 => 'nextcloud'
),
'overwritehost' => '192.168.0.12:8080',
'overwriteprotocol' => 'https',
'onlyoffice' => array (
  'verify_peer_off' => true,
),


only creds

http://192.168.0.12:8081/
onlyofficejwt

http://192.168.0.12:8081/
http://192.168.0.12:8080/





From your browser:
Nextcloud → http://localhost:8081
ONLYOFFICE → http://localhost:8080

From inside containers (important!):
Nextcloud reaches ONLYOFFICE at → http://onlyoffice
ONLYOFFICE reaches Nextcloud at → http://nextcloud


winget install Nextcloud.Talk
chmod -R u+w /var/www/onlyoffice/documentserver-example



1️⃣  8f4d79a56b89cb5ff4e68f82d392ae32f0a2e4cfd94a741c75c2e9f9ab3f07ac  
2️⃣  3e7a0c0d992eb58d72da9f16c7f10cfb0f040f35b7412ddc77c2a0b42bc48b26  
3️⃣  f6b70ff3ac45f6b942da3b67f5ff726471bc764bb6fa6b22738189c04a0c64e8  





