

# Technical Data
Timestamping Service is a HTTP service that responds to HTTP POST method

The PKI chain certificates can be found in [SK repository](https://www.skidsolutions.eu/resources/certificates/).

## General Technical Parameters

| Parameter  | Value  |
|--------------|-----------|
| Repository              | Timestamping Authority Practice Statement v9.0 [PDF](https://www.skidsolutions.eu/resources/time-stamping-principles-and-conditions-for-use/)           |
| Timestamping policy OID             | 0.4.0.2023.1.1           |
| Supported hash algorithms | SHA256, SHA384, SHA512          |
| Signing key parameter              | SK TSA CA 2023R: 4096bit RSA <br>  SK TSA CA 2023E: elliptic curve P-256         |
| Signing algorithm available             | SK TSA CA 2023E: SHA256withECDSA <br> SK TSA CA 2023R: SHA512withRSA        |
| Supported extensions in requests             | Not specified           |
| Responses to the correct requests include the following |- Status information  - Operation Okay <br>- Signing hash algorithm <br>- Timestamping policy OID <br>- Timestamp time<br>- Timestamping Service Certificate (not incl. certificate chain)<br>- Extensions in use<br>- nonce value<br>- Precision (0x01 seconds)<br>- tsa (timestamping service certificate DN)|
| Responses to the incorrect requests include the following | - Status information Rejected<br>- Error description|
| Response to the request from a client that has no access to the timestamping service| HTTP status code 403 - Forbidden|
| Response to the non-timestamping query | HTTP status code 400 - Bad request|

*All endpoints are also available via HTTPS

## Service architecture

### Production service environment parameters

![Figure: Production environment setup ](https://github.com/SK-EID/Timestamping/blob/7b740e2e95331610c514afdce45f42e05e9e7767/docs/images/sk_tsa_production.png)

_Figure: Production environment setup_

| Service URL | Signing key algorithm | TSU certificate |
|--------------|-----------|-----------|
| ht<span>tp://</span>tsa.sk.ee | ECC 256 | [SK TIMESTAMPING UNIT 2026E](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) |
| ht<span>tp://</span>tsa.sk.ee/ecc | ECC 256 | [SK TIMESTAMPING UNIT 2026E](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) |
| ht<span>tp://</span>tsa.sk.ee/rsa | RSA 4096 | [SK TIMESTAMPING UNIT 2026R](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) |


***
### Demo service environment parameters

![Figure: Demo environment setup ](https://github.com/SK-EID/Timestamping/blob/7b740e2e95331610c514afdce45f42e05e9e7767/docs/images/sk_tsa_demo.png)


_Figure: Demo environment setup_


| Service URL | Signing key algorithm | signing certificate* |
|--------------|-----------|-----------|
| ht<span>tp://</span>tsa.demo.sk.ee/tsa | ECC 256 | [DEMO SK TIMESTAMPING UNIT 2025E](https://c.sk.ee/DEMO_SK_TIMESTAMPING_UNIT_2025E.der.crt) |
| ht<span>tp://</span>tsa.demo.sk.ee/tsaecc | ECC 256 | [DEMO SK TIMESTAMPING UNIT 2025E](https://c.sk.ee/DEMO_SK_TIMESTAMPING_UNIT_2025E.der.crt) |
| ht<span>tp://</span>tsa.demo.sk.ee/tsarsa | RSA 4096 | [DEMO SK TIMESTAMPING UNIT 2025R](https://c.sk.ee/DEMO_SK_TIMESTAMPING_UNIT_2025R.der.crt) |
| ht<span>tp://</span>tsa.demo.sk.ee/tsapqc | ML-DSA-65 | [TEST of SK TIMESTAMPING UNIT PQC 2026](http://c.sk.ee/TEST_of_SK_TIMESTAMPING_UNIT_PQC_2026.der.crt) |

*PQC (Post Quantum Cryptography) demo intermediate and root certificates can be downloaded from the repository accordingly:
<br>[TEST of SK TSA CA PQC 2026](http://c.sk.ee/TEST_of_SK_TSA_CA_PQC_2026.der.crt) <br>
[TEST of SK ROOT PQC G1](http://c.sk.ee/TEST_SK_ROOT_PQC_G1.der.crt)
