# using a raspberry pi as a serial termanal to a BBC

This is relatively straightforward but has idiosyncasies.

On the BBC keyboard, type this:
```
*FX2,1
```

This will switch input from the BBC's keyboard to the serial port, which will default to 9600 8N1.

Now on a serial terminal (eg minicom on a Pi - `sudo minicom --device=/dev/ttyS0`):

This will make BBC output go to both the serial port and the BBC screen. (Prior to this, output will
go to the BBC screen even though input comes from serial.
```
*FX3,5
```

This will make the escape key work almost the same as on a BBC - pressing escape in minicom will cause
an `Escape` after `Enter` is pressed, unlike on the BBC keyboard which responds immediately. Without this,
escapes sent over the serial line will not work, and you have to go press the `Escape` key on the BBC
micro which still works even if 
```
*FX181,0
```


From the linux console, this also works to direct the output of programs rather than using a terminal:

```
stty --file=/dev/ttyS0 9600
echo -en "REM Hello\r" > /dev/ttyS0
```

`-en` changes end of line handling: -n turns off the default line ending which is CRLF, and -e and \r together
send a single carriage return, no linefeed. Without doing this, the BBC cursor is moved around one line on screen
by the LF being interpreted as a down arrow.


Sending `*FX2,0` on the serial port will switch BBC input back to the BBC keyboard.
