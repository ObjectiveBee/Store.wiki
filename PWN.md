test message

    from pwn import *
    
    conn = remote('127.0.0.1', 1234)
    conn.recvline()
    conn.send('USER')
