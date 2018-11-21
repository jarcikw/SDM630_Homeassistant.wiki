Home assistanst sensor configuration, separate sensor for each phase  
  - platform: mqtt  
    name: "ROZDZIELNIA_SDM630_CURRENT_L1"  
    state_topic: "tele/SDM630/SENSOR"  
    value_template: "{{value_json.ENERGY.Current[0]}}"  
    unit_of_measurement: 'A'  
  - platform: mqtt  
    name: "ROZDZIELNIA_SDM630_CURRENT_L2"  
    state_topic: "tele/SDM630/SENSOR"  
    value_template: "{{value_json.ENERGY.Current[1]}}"  
    unit_of_measurement: 'A'   
  - platform: mqtt  
    name: "ROZDZIELNIA_SDM630_CURRENT_L3"  
    state_topic: "tele/SDM630/SENSOR"  
    value_template: "{{value_json.ENERGY.Current[2]}}"  
    unit_of_measurement: 'A'  