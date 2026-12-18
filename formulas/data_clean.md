# Rumus Data_Clean

| Sel | Rumus |
| :--- | :--- |
| A2 | `=ARRAYFORMULA(IF(Raw!A2:A="","",Raw!A2:A))` |
| B2 | `=ARRAYFORMULA(IF(Raw!A2:A="","",LOWER(TRIM(Raw!C2:C))))` |
| C2 | `=ARRAYFORMULA(IF(Raw!A2:A="","",INT(Raw!A2:A)-IF(HOUR(Raw!A2:A)<Setting!$B$3,1,0)))` |
| D2 | `=ARRAYFORMULA(IF(Raw!A2:A="","",HOUR(Raw!A2:A)+MINUTE(Raw!A2:A)/60+IF(HOUR(Raw!A2:A)<Setting!$B$3,24,0)))` |
| E2 | `=ARRAYFORMULA(IF(Raw!A2:A="","",IF(D2:D>=Setting!$B$2,1,0)))` |
| F2 | `=ARRAYFORMULA(IF(Raw!A2:A="","",Raw!H2:H))` |
| G2 | `=ARRAYFORMULA(IF(Raw!A2:A="","",Raw!G2:G))` |
| H2 | `=ARRAYFORMULA(IF(A2:A="","",B2:B&"`|`"&TEXT(C2:C,"yyyymmdd")))` |
