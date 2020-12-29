Laravelのインストールは次のコマンドを実行  
```
composer create-project laravel/laravel FavoRes
```

storageのパーミッションを変更する必要がある。
```
chown -R myusername:www-data laravel-root-directory
find laravel-root-directory -type d -exec chmod 750 {} \;
find laravel-root-directory -type f -exec chmod 640 {} \;
chmod -R 770 laravel-root-directory/storage/ laravel-root-directory/bootstrap/cache/
```

node.js npmのインストール
```
apt update && apt upgrade
apt install -y nodejs npm
npm install n -g
n stable
apt purge -y nodejs npm
exec $SHELL -l
node -v
```

laravel jetstream インストール
```

```
