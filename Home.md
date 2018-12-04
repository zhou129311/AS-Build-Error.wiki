AS Build Error

Android Studio出现下面的异常
Process 'command 'E:\Android\android-sdk\build-tools\27.0.3\aapt.exe'' finished with non-zero exit value 1

在root目录执行
gradlew processDebugResources --debug

会定位出错误地点，修改后就可以正常编译通过了