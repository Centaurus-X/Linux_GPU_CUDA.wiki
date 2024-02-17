##  Sudo without password legitimation on ubuntu 22.04


#### With this setup, it is possible to use sudo without a legitimation on linux ubuntu server 22.04


```
sudo visudo

```

Suchen Sie nach der Zeile, die mit %sudo beginnt. Es könnte so aussehen:

```

%sudo   ALL=(ALL:ALL) ALL
```

Ändern Sie diese Zeile so, dass sie wie folgt aussieht:

```

%sudo   ALL=(ALL:ALL) NOPASSWD: ALL
```

