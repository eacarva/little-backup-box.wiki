## Why does Little Backup Box shut down by itself?

If Little Backup Box doesn't detect any storage device for 5 minutes, it shuts down. To disable the shutdown operation, connect to the Raspberry Pi via SSH and run the following command:

    sudo shutdown -c