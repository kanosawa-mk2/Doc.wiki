1.Tomcat のstartup.batを書き換える  
　\Tomcat 8.0\bin\startup.bat  
前：call "%EXECUTABLE%" start %CMD_LINE_ARGS%  
後：call "%EXECUTABLE%" **jpda** start %CMD_LINE_ARGS%  

2.startup.batを使用し、Tomcat起動

3.eclipse から　メニュー＞実行＞デバッグの構成
　poot:8000(デフォルト)を指定してデバッグ