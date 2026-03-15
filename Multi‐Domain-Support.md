1. Add 
```
SESSION_DOMAIN=.example.fr
SANCTUM_STATEFUL_DOMAINS=example.fr,subdomain1.example.fr
SESSION_SECURE_COOKIE=true
```
to the .env file if you plan to use the subdomain feature. Otherwise, you can remove this lines.

2. Add a new apache2 conf
3. If you have enabled Auth with Google, add the new subdomain to let the users connect thought all domains..