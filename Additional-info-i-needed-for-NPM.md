Okay some additional info.. i was able to get this working. There were some changes that needed to be done to do so in the env's though.
First NPM (Nginx Proxy Manager)
1 - dont use wildcard certs, need to have a unique cert for each (ui & api links) otherwise access from outside breaks
2 - API proxy host -- odic has issues so add this to advanced/settings(gear), also these are the toggles
Cache Assets = disabled | Block Common Exploits = disabled | Websockets Support = enabled | Force SSL = enabled | http/2 support = disabled
```
proxy_buffer_size 16k;
proxy_buffers 8 16k;
proxy_busy_buffers_size 24k;
large_client_header_buffers 4 16k;
```
3 - UI proxy host -- add below to the advanced/settings(gear) tweak it for your ui domain, also the toggles Cache Assets = disabled | Block Common Exploits = disabled | Websockets Support = enabled | Force SSL = enabled | http/2 support = disabled
```
# Disable NPM default security headers that break JetKVM
more_clear_headers Content-Security-Policy;
more_clear_headers Cross-Origin-Opener-Policy;
more_clear_headers Cross-Origin-Resource-Policy;

# Allow API access
add_header Access-Control-Allow-Origin "https://jet-ui.domain.com" always;
add_header Access-Control-Allow-Credentials "true" always;
add_header Access-Control-Allow-Methods "GET, POST, OPTIONS" always;
add_header Access-Control-Allow-Headers "Content-Type, Authorization" always;

# Handle preflight
if ($request_method = OPTIONS) {
    return 204;
}
```
Then for the env i changed these.
4 - env-ui edits -- *unclear if these are actually needed for the env-ui
added
```
VITE_CLOUD_URL=https://jet-ui.domain.com
```
5 - env-api edits
edited
```
REAL_IP_HEADER=X-Forwarded-For
#this was X-Real-IP before .. this kinda makes sense that i needed to change this since i am using NPM via another machine
```
added at the bottom
```
#added via Copilot suggestion/tshooting
CLOUD_URL=https://jet-ui.domain.com
```