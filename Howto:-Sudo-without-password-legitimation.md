##  Sudo without password legitimation on ubuntu 22.04


#### With this setup, it is possible to use sudo without a legitimation on linux ubuntu server 22.04


```
sudo visudo

```


Look for the line that begins with %sudo. It might look like this:



```

%sudo   ALL=(ALL:ALL) ALL
```


Change this line so that it looks like this:


```

%sudo   ALL=(ALL:ALL) NOPASSWD: ALL
```

