# Logging with Smartcard Logon

A new option sets the AUTOLOGIN flag to initiate the Smartcard Logon authentication, using only the RDP protocol security.
This option doesn't implement (yet) loging with Smartcard Logon using other security protocol (NLA, TLS).

It works using the redirected smartcard readers, using the /smartcard option.

```
/smartcard-logon[:rdp]
```
We allow the `rdp` parameter to be given, in prevision of future extensions where nla or tls would be given for other Smartcard Logon usage modes (such as Kerberos SSO, etc).


The /smartcard option is extended to take an optional argument to filter the smartcard readers that are redirected.  In some use cases, there are several smartcard readers connected to the workstation, some containing tokens and certificates that would be invalid or inconsistent for processing by the remote MS-Windows host (to the point of preventing the connection).  Those smartcard readers shall be excluded from the list forwarded to the RDP server.| =xfreerdp --smartcard=                 | ALL                                                                       |
| =xfreerdp --smartcard:foo --smartcard= | ALL                                                                       |
| =xfreerdp --smartcard:00=              | ALL                                                                       |
| =xfreerdp --smartcard:Leo=             | =XIRING Leo v2 (1234123412) 00 00= AND =XIRING Leo v2 (4321432133) 01 00= |
| =xfreerdp --smartcard:12=              | =XIRING Leo v2 (1234123412) 00 00=                                        |
| =xfreerdp --smartcard:Neo=             | =Neowave Weneo [Weneo SIM Reader] (7A7B7C7D) 02 00=                       |





```
/smartcard[:substring]
```
If given no argument /smartcard wull redirect all the local smartcard readers.
If given a substring, then only the smartcard readers whose name contain that substring (case sensitively) will be forwarded.

Several /smartcard options can be given, and then the union of all the selected smartcard readers will be forwarded.

For example with the following readers:
```
$ sudo opensc-tool --list-readers
# Detected readers (pcsc)
Nr.  Card  Features  Name
0    No    PIN pad   XIRING Leo v2 (1234123412) 00 00
1    No    PIN pad   XIRING Leo v2 (4321432133) 01 00
2    Yes             Neowave Weneo [Weneo SIM Reader] (7A7B7C7D) 02 00
```

| Command                                | Redirected smartcard readers                                              |
| ---------------------------------------- | ------------------------------------------------------------------------- |
| `xfreerdp --smartcard`                 | ALL                                                                       |
| `xfreerdp --smartcard:foo --smartcard` | ALL                                                                       |
| `xfreerdp --smartcard:00`              | ALL                                                                       |
| `xfreerdp --smartcard:Leo`             | `XIRING Leo v2 (1234123412) 00 00` AND `XIRING Leo v2 (4321432133) 01 00` |
| `xfreerdp --smartcard:12`              | `XIRING Leo v2 (1234123412) 00 00`                                        |
| `xfreerdp --smartcard:Neo`             | `Neowave Weneo [Weneo SIM Reader] (7A7B7C7D) 02 00`                       |
