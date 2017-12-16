# 一、如何获取崩溃报告
1.如果电脑是windows，手机连接上itools，点击高级功能，点击崩溃日志，即可看到系统截获到的崩溃日志，选择导出，再进行具体的分析。
2.如果电脑是mac，手机连接上mac，打开xode--->点击菜单windows---->选择Devices---->点击View Devices Logs，即可看到崩溃日志列表
# 二、如何跑monkey
1. 在真机中的设置界面，将除带测试app外其他app的通知提示样式设置为无
2. 将真机链接到mac电脑，打开instruments
3. 选择instrument  iOS->all->Automation，点击choose
4. 在choose target中选择真机中的待测试app
5. 在scripts栏中添加Monkey脚本（monkey脚本可在svn上获取）
6. 完成以上设置后点击start
# 三、如何测试性能
测试资源占用类（如cpu、内存），常用的工具是：mac本+xode/真机debug版+instrument
步骤：
1. 将真机链接到mac电脑，打开instruments
2. 选择instrument  iOS->all->（这里选择需要测试的项，如cpu或者memory），点击choose
3. 在choose target中选择真机中的待测试app
4. 完成以上设置后点击record
5. 完成待测试的操作的，点击stop 
6. 可以很方便看到程序的cpu和memory的曲线图及具体的数值，如下图
http://appstest.baidu.com/image/jackeroo-ios-xingneng.jpg
# 四、如何测试内存泄漏
ios不能像java那样对内存自动释放，只能手动释放内存，在开发过程中大量的内存泄露会影响程序的运行。苹果提供了instrument检测工具，可以方便快捷的检测出程序中的内存泄露
步骤：
1. 打开instruments
2. 选择library中的leaks和Allocations
3. 出现红柱就表示有内存泄露，我们可以点击堆栈，查看到哪一行代码泄露
http://appstest.baidu.com/image/jackeroo-ios-xielou.png