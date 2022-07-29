
# npm  

To run payments for the last concluded cycle: 

```bash
$ npm run pay
```

To run payments for a specific cycle: 

```bash
$ npm run pay -- --cycle=<CYCLE>
```

You can use the following flags as required: 
* `-d, --dry-run` : the script will not execute any payment but display all payment-related information. 
* `--confirm` : if not in dry-run mode, the script will NOT ask you to confirm the payments. 
* `-w, --work-dir`: specify the directory where configuration files are found and payment report CSV files will be persisted.

