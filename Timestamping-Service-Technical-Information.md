
# Technical Data
Timestamping Service is a HTTP service that responds to HTTP POST method

The PKI chain certificates can be found in [SK repository](https://www.skidsolutions.eu/resources/certificates/).


![Figure 5: Production environment setup starting 24.01.2024](https://github.com/SK-EID/Timestamping/blob/main/docs/images/fig_5_TSA_TO%20BE_live.png?raw=true)

_Figure 5: Production environment setup_


## Service Endpoints
| Parameter  | Value  |
|--------------|-----------|
| LIVE Service address |<b>Issuer CN=SK TSA CA 2023E</b><br> ht<span>tp://</span>tsa.sk.ee  <br> ht<span>tp://</span>tsa.sk.ee/ecc <br> <br> <b>Issuer CN=SK TSA CA 2023R</b><br> ht<span>tp://</span>tsa.sk.ee/rsa <br> <br> All endpoints available also via HTTPS. <br> <br> TLS certificate for HTTPS endpoint to be included in the client application trust list is available at [https://c.sk.ee/tsa-tls/tsa_sk_ee.crt](https://c.sk.ee/tsa-tls/tsa_sk_ee.crt) |
| LIVE Service certificate             | [SK TIMESTAMPING UNIT 2024E](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) <br> [SK TIMESTAMPING UNIT 2024R](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) |
| TEST environment endpoints             | <b>Issuer CN=TEST of SK TSA CA 2023E<br> </b>ht<span>tp://</span>tsa.demo.sk.ee/tsa (ECC-256 TSU Public Key certificate)    <br><br><b>Issuer CN=TEST of SK TSA CA 2023E</b><br>ht<span>tp://</span>tsa.demo.sk.ee/tsaecc (ECC-256 TSU Public Key certificate) <br> <br><b>Issuer CN=TEST of SK TSA CA 2023R</b><br>ht<span>tp://</span>tsa.demo.sk.ee/tsarsa (RSA-4096 TSU Public Key certificate)  <br> <br> All TEST endpoints available also via HTTPS <br> <br>  TLS certificate for HTTPS endpoint to be included in the client application trust list is available at [https://c.sk.ee/tsa-tls/tsa_demo_sk_ee.crt](https://c.sk.ee/tsa-tls/tsa_demo_sk_ee.crt)| 
| TEST Service certificates             | [DEMO SK TIMESTAMPING UNIT 2025E](https://c.sk.ee/DEMO_SK_TIMESTAMPING_UNIT_2025E.der.crt) <br> [DEMO SK TIMESTAMPING UNIT 2025R](https://c.sk.ee/DEMO_SK_TIMESTAMPING_UNIT_2025R.der.crt)         |

| Parameter  | Value  |
|--------------|-----------|
| Repository              | Timestamping Authority Practice Statement v7.0 [PDF](https://www.skidsolutions.eu/resources/time-stamping-principles-and-conditions-for-use/)           |
| Timestamping policy OID             | 0.4.0.2023.1.1           |
|Supported hash algorithms | SHA256, SHA384, SHA512          |
| Signing key parameter              |SK TSA CA 2023R: 4096bit RSA <br>  SK TSA CA 2023E: elliptic curve P-256         |
| Signing algorithm available             | SK TSA CA 2023E: SHA256withECDSA <br> SK TSA CA 2023R: SHA512withRSA        |
| Supported extensions in requests             | Not specified           |
| Responses to the correct requests include the following |- Status information  - Operation Okay <br>- Signing hash algorithm <br>- Timestamping policy OID <br>- Timestamp time<br>- Timestamping Service Certificate (not incl. certificate chain)<br>- Extensions in use<br>- nonce value<br>- Precision (0x01 seconds)<br>- tsa (timestamping service certificate DN)|
| Responses to the incorrect requests include the following | - Status information Rejected<br>- Error description|
| Response to the request from a client that has no access to the timestamping service| HTTP status code 403 - Forbidden|
|Response to the non-timestamping query | HTTP status code 400 - Bad request|
 

