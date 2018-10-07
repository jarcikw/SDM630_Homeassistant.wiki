sensors.yaml

`  - platform: mqtt`
    `name: "SDM630_ActivePowerL1"`
    `state_topic: "stat/SDM630/STATUS10"`
    `value_template: "{{ value_json['StatusSNS']['ENERGY'].ActivePower[0]}}"`
    `unit_of_measurement: 'W'`
