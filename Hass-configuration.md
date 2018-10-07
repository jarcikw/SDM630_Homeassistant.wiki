sensors.yaml

Extract ActivePower value from JSON string <br />
`22:20:00 MQT: stat/SDM630/STATUS10 = {"StatusSNS":{"Time":"2018-10-07T22:20:00","ENERGY":{"Total":131.091,**"ActivePower":[155,70,29]**,"ReactivePower":[-48,-11,-52],"Factor":[0.95,0.99,0.49],"Voltage":[247,244,245],"Current":[0.655,0.225,0.243]}}}`

to sensor format

`  - platform: mqtt` <br />
    `name: "SDM630_ActivePowerL1"`<br />
    `state_topic: "stat/SDM630/STATUS10"`<br />
    `value_template: "{{ value_json['StatusSNS']['ENERGY'].ActivePower[0]}}"`<br />
    `unit_of_measurement: 'W'`<br />

`  - platform: mqtt` <br />
    `name: "SDM630_ActivePowerL2"`<br />
    `state_topic: "stat/SDM630/STATUS10"`<br />
    `value_template: "{{ value_json['StatusSNS']['ENERGY'].ActivePower[1]}}"`<br />
    `unit_of_measurement: 'W'`<br />

`  - platform: mqtt` <br />
    `name: "SDM630_ActivePowerL3"`<br />
    `state_topic: "stat/SDM630/STATUS10"`<br />
    `value_template: "{{ value_json['StatusSNS']['ENERGY'].ActivePower[2]}}"`<br />
    `unit_of_measurement: 'W'`<br />