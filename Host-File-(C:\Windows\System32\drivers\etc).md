`# Global configurations (Must be at the top)`

`worker_processes  1;`

`events {`
    `worker_connections  1024;`
`}`

`# The parent HTTP context block`
`http {`
    `# Expand global buffer limits to prevent Cookie Bloat crashes`
    `client_header_buffer_size 8k;``# Global configurations (Must be at the top)`

`worker_processes  1;`

`events {`
    `worker_connections  1024;`
`}`

`# The parent HTTP context block`
`http {`
    `# Expand global buffer limits to prevent Cookie Bloat crashes`
    `client_header_buffer_size 8k;`
    `large_client_header_buffers 4 32k;`
    `include       mime.types;`
    `default_type  application/octet-stream;`
    `sendfile        on;`
    `keepalive_timeout  65;`

    `# Redirect all HTTP traffic to HTTPS automatically`

    `server {`

        `listen       80;`
        `server_name  localhost finearts.test lifestyles.test app.internal;`
        `return 301 https://$host$request_uri;`
    `}`

    `# Secure local HTTPS server block`

    `server {`

        `listen       443 ssl;`
        `server_name    localhost finearts.test lifestyles.test app.internal;`


        `# Paths to your mkcert local SSL certificates`

        `ssl_certificate      ssl/localhost+3.pem;`
        `ssl_certificate_key  ssl/localhost+3-key.pem;`

        `# Recommended local development SSL settings`

        `ssl_protocols        TLSv1.2 TLSv1.3;`
        `ssl_ciphers          HIGH:!aNULL:!MD5;`
	
	`# Allow image binary uploads up to 15MB`

	`client_max_body_size 15M;`
        
    `location / {`

        `# Route traffic to your local .NET application`

        `proxy_pass         http://127.0.0.1:5000;`
        `proxy_http_version 1.1;`

        `# Stream large image file payloads directly without disk-caching in Nginx`

        `proxy_request_buffering off;`
        `proxy_buffering off;`

        `# -----------------------------------------------------------`
        `# CRITICAL AUTH FIXES: Prevent Token Buffering and Cookie Stripping`
        `# -----------------------------------------------------------`

        `proxy_pass_header       Set-Cookie;`
        `proxy_cookie_path       / /;`
        `proxy_cookie_domain     127.0.0.1 $host;`
        
        `# Disable caching policies that intercept authorization payloads`

        `proxy_no_cache          $http_authorization;`
        `proxy_cache_bypass      $http_authorization;`

        `# Forward original protocol metadata down to .NET            `
        `# Forward headers so .NET reads the multi-tenant host context accurately`

        `proxy_set_header   Host $host;`
        `proxy_set_header   X-Real-IP $remote_addr;`
        `proxy_set_header   X-Forwarded-Host $host;`
        `proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;`
        `proxy_set_header   X-Forwarded-Proto $scheme; `
	
	`# Tells Kestrel the original request was HTTPS`
        
        `# WebSocket and connection persistence headers`
        `proxy_set_header   Upgrade $http_upgrade;`
        `proxy_set_header   Connection "upgrade";`
        `proxy_cache_bypass $http_upgrade;`

        `# -----------------------------------------------------------`
        `# OPTIONAL CORS (Include this if frontend app hits backend cross-domain)`
        `# -----------------------------------------------------------`
        `# add_header 'Access-Control-Allow-Credentials' 'true' always;`
        `# add_header 'Access-Control-Expose-Headers' 'Set-Cookie' always;`
    `}`
    `}`
`}`
    `large_client_header_buffers 4 32k;`
    `include       mime.types;`
    `default_type  application/octet-stream;`
    `sendfile        on;`
    `keepalive_timeout  65;`

    `# Redirect all HTTP traffic to HTTPS automatically`

    `server {`

        `listen       80;`
        `server_name  localhost finearts.test lifestyles.test app.internal;`
        `return 301 https://$host$request_uri;`
    `}`

    `# Secure local HTTPS server block`

    `server {`

        `listen       443 ssl;`
        `server_name    localhost finearts.test lifestyles.test app.internal;`


        `# Paths to your mkcert local SSL certificates`

        `ssl_certificate      ssl/localhost+3.pem;`
        `ssl_certificate_key  ssl/localhost+3-key.pem;`

        `# Recommended local development SSL settings`

        `ssl_protocols        TLSv1.2 TLSv1.3;`
        `ssl_ciphers          HIGH:!aNULL:!MD5;`
	
	`# Allow image binary uploads up to 15MB`

	`client_max_body_size 15M;`
        
    `location / {`

        `# Route traffic to your local .NET application`

        `proxy_pass         http://127.0.0.1:5000;`
        `proxy_http_version 1.1;`

        `# Stream large image file payloads directly without disk-caching in Nginx`

        `proxy_request_buffering off;`
        `proxy_buffering off;`

        `# -----------------------------------------------------------`
        `# CRITICAL AUTH FIXES: Prevent Token Buffering and Cookie Stripping`
        `# -----------------------------------------------------------`

        `proxy_pass_header       Set-Cookie;`
        `proxy_cookie_path       / /;`
        `proxy_cookie_domain     127.0.0.1 $host;`
        
        `# Disable caching policies that intercept authorization payloads`

        `proxy_no_cache          $http_authorization;`
        `proxy_cache_bypass      $http_authorization;`

        `# Forward original protocol metadata down to .NET            `
        `# Forward headers so .NET reads the multi-tenant host context accurately`

        `proxy_set_header   Host $host;`
        `proxy_set_header   X-Real-IP $remote_addr;`
        `proxy_set_header   X-Forwarded-Host $host;`
        `proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;`
        `proxy_set_header   X-Forwarded-Proto $scheme; `
	
	`# Tells Kestrel the original request was HTTPS`
        
        `# WebSocket and connection persistence headers`
        `proxy_set_header   Upgrade $http_upgrade;`
        `proxy_set_header   Connection "upgrade";`
        `proxy_cache_bypass $http_upgrade;`

        `# -----------------------------------------------------------`
        `# OPTIONAL CORS (Include this if frontend app hits backend cross-domain)`
        `# -----------------------------------------------------------`
        `# add_header 'Access-Control-Allow-Credentials' 'true' always;`
        `# add_header 'Access-Control-Expose-Headers' 'Set-Cookie' always;`
    `}`
    `}`
`}`