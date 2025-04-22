docker 安装命令
docker run -d --restart=unless-stopped \
-p 8080:8080 \
-v /root/bepusdt/conf.toml:/usr/local/bepusdt/conf.toml \
-v /root/bepusdt/sqlite.db:/var/lib/bepusdt/sqlite.db \
-e TG_BOT_ADMIN_ID= \
-e TG_BOT_TOKEN= \
-e USDT_RATE=~0.98 \
-e AUTH_TOKEN= \
-e APP_URI= \
v03413/bepusdt:latest
参数参考:conf.example.toml