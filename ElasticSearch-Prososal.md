![image](https://github.com/kubearmor/KubeArmor/assets/55346934/510243f2-f999-44b3-be6b-d33ecdf02538)

## 1 Discovery Engine 

The proposed design has Elasticsearch which will store logs a period of time(lets assume a week) and discovery engine will query the Elastic Search for aggregated data and recommend policy based on it.
## 2 Audit logs with KIEM 
Another thing we can do is that we can run is storing audit logs and KIEM report and based on it can run a query to get all the used permission by a subject and then compare it with already given rules to recommend over privilege subjects. 
