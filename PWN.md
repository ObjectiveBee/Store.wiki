<details><summary>CLICK ME</summary>
<p>

```python
from pwn import *
    
conn = remote('127.0.0.1', 1234)
conn.recvline()
conn.send('USER')
conn.recvuntil(' ', drop=True)
conn.recvline()
conn.close
```

</p>
</details>

other message

![image](https://github.com/ObjectiveBee/Store/blob/main/test.png)
