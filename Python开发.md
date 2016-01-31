## Python代码片段
### 执行系统命令
简单调用
```python
import subprocess
subprocess.call (["cmd", "arg1", "arg2"],shell=True)
```
获取输出
```Python
import subprocess
p = subprocess.Popen('ls', shell=True, stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
for line in p.stdout.readlines():
    print line,
retval = p.wait()
```
