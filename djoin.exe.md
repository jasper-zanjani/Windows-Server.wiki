`domain`
`loadfile`
`localos`
`machine`
`provision`
`requestodj`
`savefile`
`windowspath`

Perform an offline domain join for a Nano Server <sup>Zacker: 46</sup>
```cmd
djoin /provision /domain practicelabs /machine PLABNANOSRV01 /savefile .\odjblob
```
Load the `odjblob` file created offline on the Nano Server.
```cmd
djoin /requestodj /loadfile c:\odjblob /windowspath c:\windows /localos
```
