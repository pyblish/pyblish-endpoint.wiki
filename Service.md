Service Requirements.

- Service MUST be callable on it's own.
 
 ```python
 # E.g.
 import myservice
 service = myservice.MyService()
 print service.instances()
 # -> [{"instance": "Instance01"}]
 ```