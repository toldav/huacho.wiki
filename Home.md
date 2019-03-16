Welcome to the huacho wiki!

...................................................................
`The nodev mount option specifies that the filesystem cannot contain special devices: This is a security precaution. You don't want a user world-accessible filesystem like this to have the potential for the creation of character devices or access to random device hardware.`



`noexec Do not allow execution of any binaries on the mounted`
`file system. This option might be useful for a server`
`that has file systems containing binaries for architec-`
`tures other than its own.`

`The nosuid mount option specifies that the filesystem cannot contain set userid files. Preventing setuid binaries on a world-writable filesystem makes sense because there's a risk of root escalation or other awfulness there.`