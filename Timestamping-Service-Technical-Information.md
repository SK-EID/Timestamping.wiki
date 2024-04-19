
# Technical Data
Timestamping Service is a HTTP service that responds to HTTP POST method

## Service Endpoints
| Parameter  | Value  |
|--------------|-----------|
| LIVE Service address | <b>Issuer CN=EE Certification Centre Root CA<br></b> [http://tsa.sk.ee](http://tsa.sk.ee) <br> [https://tsa.sk.ee](https://tsa.sk.ee) <br> <br> <b>Issuer CN=SK TSA CA 2023E</b><br> [http://tsa.sk.ee/ecc](http://tsa.sk.ee/ecc) <br> <b>Issuer CN=SK TSA CA 2023R</b><br> [http://tsa.sk.ee/rsa](http://tsa.sk.ee/rsa) <br> <br> All TEST endpoints available also via HTTPS. <br> TLS certificate for HTTPS endpoint to be included in the client application trust list is available at [https://c.sk.ee/tsa-tls/tsa_sk_ee.crt](https://c.sk.ee/tsa-tls/tsa_sk_ee.crt) |
| LIVE Service certificate             | [SK TIMESTAMPING AUTHORITY 2023](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) <br> [SK TIMESTAMPING UNIT 2024E](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) <br> [SK TIMESTAMPING UNIT 2024R](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) |
| TEST environment endpoints             | <b>Issuer CN=TEST of SK TSA CA 2023E<br> </b>[http://tsa.demo.sk.ee/tsa] (http://tsa.demo.sk.ee/tsa) (ECC-256 TSU Public Key certificate)    <br><br><b>Issuer CN=TEST of SK TSA CA 2023E</b><br>[http://tsa.demo.sk.ee/tsaecc](http://tsa.demo.sk.ee/tsaecc) (ECC-256 TSU Public Key certificate) <br> <br><b>Issuer CN=TEST of SK TSA CA 2023R</b><br>[http://tsa.demo.sk.ee/tsarsa](http://tsa.demo.sk.ee/tsarsa) (RSA-4096 TSU Public Key certificate)  <br> <br> All TEST endpoints available also via HTTPS <br> <br>  TLS certificate for HTTPS endpoint to be included in the client application trust list is available at [https://c.sk.ee/tsa-tls/tsa_demo_sk_ee.crt](https://c.sk.ee/tsa-tls/tsa_demo_sk_ee.crt)| 
| TEST Service certificates             | [DEMO SK TIMESTAMPING AUTHORITY 2020](https://www.skidsolutions.eu/upload/files/DEMO_SK_TIMESTAMPING_AUTHORITY_2020.der.cer) <br> [DEMO SK TIMESTAMPING AUTHORITY 2023E](https://c.sk.ee/demo_tsu_rsa_2023.der.crt) <br> [DEMO SK TIMESTAMPING AUTHORITY 2023R](https://c.sk.ee/demo_tsu_ecc_2023.der.crt)         |

| Parameter  | Value  |
|--------------|-----------|
| Repository              | Timestamping Authority Practice Statement v7.0 [PDF](https://www.skidsolutions.eu/resources/time-stamping-principles-and-conditions-for-use/)           |
| Timestamping policy OID             | 0.4.0.2023.1.1           |
|Supported hash algorithms | SHA256, SHA384, SHA512          |
| Signing key parameter              |2048bit RSA,  4096bit RSA, elliptic curve P-256         |
| Signing algorithm available             | SHA512withRSA, SHA256withECDSA        |
| Supported service policies             | 0.4.0.2023.1.1          |
| Supported extensions in requests             | Not specified           |
| Responses to the correct requests include the following |- Status information  - Operation Okay <br>- Signing hash algorithm <br>- Timestamping policy OID <br>- Timestamp time<br>- Timestamping Service Certificate (not incl. certificate chain)<br>- Extensions in use<br>- nonce value<br>- Precision (0x01 seconds)<br>- tsa (timestamping service certificate DN)|
| Responses to the incorrect requests include the following | - Status information Rejected<br>- Error description|
| Response to the request from a client that has no access to the timestamping service| HTTP status code 403 - Forbidden|
|Response to the non-timestamping query | HTTP status code 400 - Bad request|
 

