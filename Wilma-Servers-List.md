SDK function `getWilmaServers` returns servers list response.

````
from wilmasdk.sdk import WilmaSDK

sdk = WilmaSDK()
servers = sdk.getWilmaServers()

if servers.is_error():
    print(servers.get_exception())
    exit(-1)
else:
    print(servers.get_wilma_servers()) # List of servers, dist object
    # Server example object: {'url': 'https://ahlman.inschool.fi', 'name': 'Ahlmanin ammatti- ja aikuisopisto, Tampere'}
    exit(0)
````

For signing in, you need the `url` from server object