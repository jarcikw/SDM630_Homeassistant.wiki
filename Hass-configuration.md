sensors.yaml

`  - platform: mqtt` <br />
    `name: "SDM630_ActivePowerL1"`<br />
    `state_topic: "stat/SDM630/STATUS10"`<br />
    `value_template: "{{ value_json['StatusSNS']['ENERGY'].ActivePower[0]}}"`<br />
    `unit_of_measurement: 'W'`<br />

`  - platform: mqtt` <br />
    `name: "SDM630_ActivePowerL1"`<br />
    `state_topic: "stat/SDM630/STATUS10"`<br />
    `value_template: "{{ value_json['StatusSNS']['ENERGY'].ActivePower[1]}}"`<br />
    `unit_of_measurement: 'W'`<br />

`  - platform: mqtt` <br />
    `name: "SDM630_ActivePowerL1"`<br />
    `state_topic: "stat/SDM630/STATUS10"`<br />
    `value_template: "{{ value_json['StatusSNS']['ENERGY'].ActivePower[2]}}"`<br />
    `unit_of_measurement: 'W'`<br />