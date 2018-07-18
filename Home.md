`'''Neste primeiro programa estou deixando a lista de switches em uma lista.`
`Nos proximos, tentarei explicar como salvar a lista em um arquivo externo em csv ou xml.'''`

`import telnetlib`
`from getpass import getpass`

`user = 'joao.beca'                             # Seu usuario`
`password = getpass()`
`host = ['1.1.1.1', '2.2.2.2']                  # lista de IPs à alterar`
`for i in host:`
    `telnet = telnetlib.Telnet(host=i)`
    `telnet.read_until(b'username: ')`
    `telnet.write(user.encode('ascii') + b'\n')`
    `telnet.read_until(b'password: ')`
    `telnet.write(password.encode('ascii') + b'\n')`
    `hostname = telnet.write(b"conf t\n")                    #comandos executados`
    `telnet.read_until(b"(config)#", timeout=5)`
    `telnet.write(b"ip domain name joaobeca.com\n")`
    `telnet.read_until(b"(config)#", timeout=5)`
    `telnet.write(b"crypto key generate rsa general-keys modulus 2048\n")`
    `telnet.read_until(b"(config)#", timeout=300)`
    `telnet.write(b"line vty 0 15\n")`
    `telnet.read_until(b"(config-line)#", timeout=5)`
    `telnet.write(b"transport input ssh\n")`
    `telnet.read_until(b"(config-line)#", timeout=5)`
    `telnet.write(b"exit\n")`
    `print(telnet.read_all().decode('ascii'))`
    `telnet.close()`

`print()`
`print("Execution finished!")`


