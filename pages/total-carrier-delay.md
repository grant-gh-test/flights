---
title: Total Carrier Delay
---

```gsql total_carrier_delay
from flights select carriers.name as carrier_name, sum(dep_delay) as total_delay where dep_delay is not null group by carrier_name order by total_delay desc limit 10
```

<BarChart data=total_carrier_delay x=carrier_name y=total_delay />