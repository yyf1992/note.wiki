# macOS安装软件问题
## 打开任何来源
* 终端执行 `sudo spctl --master-disable`
* 系统偏好设置->安全性和隐私->通用->勾选任何来源
## 提示"xxx已损坏,应该把它移入废纸篓"
终端执行`sudo xattr -rd com.apple.quarantine /Applications/xxx.app`
## 安装brew遇到 Failed to connect to raw.githubusercontent.com port 443: Connection refused
终端尝试执行`sudo gem install redis`