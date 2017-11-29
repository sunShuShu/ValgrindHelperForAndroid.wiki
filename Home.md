# 原理  
* 安装Valgrind：  
解压valgrind压缩包，将压缩包中的Inst/Data/Local/Inst拷贝到设备上的/data/local。  
*（你也可以自己去Valgrind官网下载源码，自己编译。）*
* 用Valgrind启动安卓app：  
1.引导用户输入后面要用到的信息。  
2.把下面的内容写到文件中，（我把它命名为了start\_valgrind.sh），然后移到设备的/data/local文件夹中。
```
#!/system/bin/sh
PACKAGE="${PACKAGE_NAME}"
VGPARAMS='${VALGRIND_PARAMS}'
export TMPDIR=/data/data/$PACKAGE
exec /data/local/Inst/bin/valgrind $VGPARAMS $*
```  
3.替换app的库。测试的时候我发现，即使是debug的安装包，Android Studio安装到设备上的app库也不包含符号表。这会导致导出的Valgrind日志中没法显示出问题的文件名、函数名等信息。所以这个脚本会把带符号表的库替换到设备的/data/data/$PACKAGE_NAME/lib中。  
*（如果想判断一个库中是否带有符号表，可以用nm命令）*  
4.设置安卓设备的系统属性。在终端中执行下面的命令：  
```
adb shell setprop wrap.$PACKAGE_NAME "logwrapper /data/local/start_valgrind.sh"
```  
5.强制关闭并启动app
```
adb shell am force-stop $PACKAGE_NAME
adb shell am start -a android.intent.action.MAIN -n "$PACKAGE_NAME/.$APP_MAIN_ACTIVITY"
```  
6.用上面的命令，强制关闭app。之后从设备上取回Valgrind日志。  
```
adb pull "/sdcard/$LOG_PATH"
```  

# FAQ  
Q: valgrind_test测试正常，但是我自己的工程中没有产生日志？  
A: app需要有读写sd卡文件的权限。  
  
Q: 用完这个脚本之后，为什么我的app启动速度变得特别慢？  
A: 可能是因为使用这个脚本启动了你的app之后，直接退出了脚本，没有用这个脚本关闭app。可以尝试重启你的安卓设备。  

Q: 用脚本启动了我的app之后，可以断开设备和电脑的连接吗？  
A: 可以。只要在测试完app之后，重新把设备和电脑连上，继续执行脚本就可以了。  

Q: 我不想用你提供的Valgrind，我可以自己从官网下载吗？  
A: 没有任何问题，其实我提供的压缩包就是官方代码编译的。如果你想自己编译Valgrind，可以参考[官网](http://valgrind.org)，只要将编译好的Inst文件夹放到设备/data/local中就可以了。  

Q: 你的脚本对输入参数做的检查太严格了，比如说我没有带符号表的库，怎么用这个脚本呢？  
A: 你可以直接在脚本后面加4个参数，分别为Valgrind参数、app包名、MainActivity名、带符号表的库文件夹路径。哪个参数不想填，可以直接留空。比如：
```
./sss_valgrind_android.sh "" "com.sunshushu.test" "MainActivity" ""
```

# One more thing
感谢stackoverflow上[bitek的回答](http://stackoverflow.com/a/19235439/313113)  
