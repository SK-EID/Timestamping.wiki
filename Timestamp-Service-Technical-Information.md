# Abstract
Time-stamping Service is a HTTP service that responds to HTTP POST method.

# Technical Data
| Parameter  | Value  |
|--------------|-----------|
| Service address | [http://tsa.sk.ee/](http://tsa.sk.ee/) <br> [https://tsa.sk.ee/](https://tsa.sk.ee/)|
| Service certificate             | [SK TIMESTAMPING AUTHORITY 2023](http://www.skidsolutions.eu/Repositoorium/SK-sertifikaadid/ajatempliteenuse-sertifikaadid)          |
| Repository              | SK ID Solutions AS Time-Stamping Authority Practice Statement v6.0 [PDF](https://www.skidsolutions.eu/upload/files/SK_TSA_PS_v6_0_20211215.pdf) <br><br> Previous versions are available at [https://www.skidsolutions.eu/repositoorium/ajatembelduse-pohimotted/](https://www.skidsolutions.eu/repositoorium/ajatembelduse-pohimotted/)          |
| Time-Stamping policy OID             | 0.4.0.2023.1.1           |
| Test environment endpoints             | [http://tsa.demo.sk.ee/tsa/](http://tsa.demo.sk.ee/tsa/) <br><br>[https://tsa.demo.sk.ee/tsa/](https://tsa.demo.sk.ee/tsa/)          |
|Supported hash algorithms | SHA256, SHA384, SHA512          |
| Signing key parameter              |2048bit RSA           |
| Signing algorithm              | SHA512withRSA          |
| Supported service policies             | 0.4.0.2023.1.1          |
| Supported extensions in requests             | Not specified           |
| Responses to the correct requests include the following |- Status information  - Operation Okay <br>- Signing hash algorithm <br>- Time-Stamping policy OID <br>- Timestamp time<br>- Time-stamping Service Certificate (not incl. certificate chain)<br>- Extensions in use<br>- nonce value<br>- Precision (0x01 seconds)<br>- tsa (timestamping service certificate DN)|
| Responses to the incorrect requests include the following | - Status information Rejected<br>- Error description|
| Response to the request from a client that has no access to the time-stamping service| HTTP status code 403 - Forbidden|
|Response to the non-time-stamping query | HTTP status code 400 - Bad request|
 