# Create UDT Port

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |


| Parameter            | Type   | Required | Default |  Comment  |
| -------------------- | ------ | -------- | ------- | --------- | 
| NodeID               | int    | yes      |         | validate if node with NodeId exists | 
| PortIndex            | int    | yes      |         | no validation | 
| Name                 | string | yes      |         | 255 symbols maximum | 
| MACAddress           | string | yes      |         | 12 symbols 0-9, A-F, possible deilmiters : or - | 
| IsMonitored          | bool   | no       | true    |   | 
| PortType             | int    | no       | 6       | only values from "select type from InterfaceTypes" are allowable | 
| Speed                | int    | no       | 0       | no validation | 
| Duplex               | int    | no       | 0       | only 0 - 4 are allowed | 
| TrunkMode            | int    | no       | 0       | allowed: 0, 1, 2 | 
| PortDescription      | string | no       |         | 255 symbols maximum | 
| OperationalStatus    | int    | no       | 1       | allowed 1- 7 | 
| AdministrativeStatus | int    | no       | 0       | allowed 0 - 3 | 
| IgnorePortRules      | bool   | no       | false   |   | 
| Flag                 | int    | no       | 0       |   | 
| IsMissing            | bool   | no       | false   |   | 
| StatusLED            | string | no       |         | this parameter has to be skipped. it depends on AdministrativeStatus | 
| IsExcluded           | bool   | no       | false   |   | 
| OrionIdPrefix        | string | no       |         | this parameter is dependent on OperationalStatus and cannot be input parameter | 

# Updated UDT Port

# Delete UDT Port