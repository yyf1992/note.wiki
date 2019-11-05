## redis自启动设置
* 增加配置`sudo vim /Library/LaunchDaemons/io.redis.redis-server.plist`
 ```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>io.redis.redis-server</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/redis-server</string>
        <string>/usr/local/etc/redis.conf</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```
* 加载文件`sudo launchctl load /Library/LaunchDaemons/io.redis.redis-server.plist`
* 启动`sudo launchctl start io.redis.redis-server`
* 关闭`sudo launchctl stop io.redis.redis-server`

## mysql自启动设置
* 增加配置文件`sudo vi /Library/LaunchDaemons/com.mysql.mysql.plist`
```
<?xml version="1.0" encoding="UTF-8"?>    
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">    
<plist version="1.0">    
  <dict>    
    <key>KeepAlive</key>    
    <true/>    
    <key>Label</key>    
    <string>com.mysql.mysqld</string>    
    <key>ProgramArguments</key>    
    <array>    
    <string>/usr/local/bin/mysqld</string>    
    <string>--user=root</string>    
    </array>      
  </dict>    
</plist>
```
* 加载`sudo launchctl load -w /Library/LaunchDaemons/com.mysql.mysql.plist`