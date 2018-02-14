Welcome to the python-orange-funbox wiki!

1. Let's initialize package first:
`import funbox`
`funbox = funbox.FunBox("http://192.168.1.1", "admin")`

2. Get some device informations
`import json`
`info = funbox.DeviceInfo()`
`print json.dumps(info, indent=4)`

3. Get some statistics
`wan = funbox.NMC.getWANStatus()`
`dsl_mibs = funbox.NeMo.Intf.data.getMIBs('dsl')`
`dsl0_stats = funbox.NeMo.Intf.dsl0.getDSLStats()`
`wifi_stats = funbox.NMC.Wifi.getStats()`

`for key in ['DownstreamCurrRate', 'UpstreamCurrRate']:`
	`print("%20s: %s" % (key, str(dsl_mibs['result']['status']['dsl']['dsl0'][key])))`
`for key in ['TransmitBlocks', 'ReceiveBlocks']:`
	`print("%20s: %16s" % (key, str(dsl0_stats['result']['status'][key])))`
`for key in ['TxBytes', 'RxBytes']:`
	`print("%20s: %16s" % (key, str(wifi_stats['result']['data'][key])))`