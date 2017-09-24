
### Protocol
- Skycoin's protocol encoding appears to be based on Go's `encoding/binary` package.  In order to serialize/deserialize data you are required to know the structure ahead of time and reflection is essential for generalizing the methods.