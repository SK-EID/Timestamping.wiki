# Technical Data


For environment-specific endpoint details, see:
- [Production Service](https://github.com/SK-EID/Timestamping/wiki/Service-Technical-Information#production-service)
- [Demo Service](https://github.com/SK-EID/Timestamping/wiki/Service-Technical-Information#demo-service)

<table>
<thead>
<tr>
<th>Parameter</th>
<th>SK Qualified Electronic Time Stamp</th>
<th>SK Electronic Time Stamp (RFC 3161)</th>
</tr>
</thead>
<tbody>
<tr>
<td>Timestamping policy OID</td>
<td colspan="2">0.4.0.2023.1.1</td>
</tr>
<tr>
<td>TSU signing key algorithm</td>
<td>elliptic curve P-256<br>RSA 4096</td>
<td>ML-DSA-65</td>
</tr>
<tr>
<td>TSU signature algorithm</td>
<td>SHA256withECDSA<br>SHA512withRSA</td>
<td>id-ml-dsa-65</td>
</tr>
<tr>
<td>Supported hash algorithms</td>
<td>SHA256, SHA384, SHA512</td>
<td>SHA256, SHA384, SHA512</td>
</tr>
<tr>
<td>Supported extensions in requests</td>
<td>Not specified</td>
<td>Not specified</td>
</tr>
<tr>
<td>Responses to the correct requests include the following</td>
<td colspan="2">- Status information - Operation Okay<br>- Signing hash algorithm<br>- Timestamping policy OID<br>- Timestamp time<br>- Timestamping Service Certificate (not incl. certificate chain)<br>- Extensions in use<br>- nonce value<br>- Precision (0x01 seconds)<br>- tsa (timestamping service certificate DN)</td>
</tr>
<tr>
<td><code>qcStatements</code> in response</td>
<td>✅ esi4-qtstStatement-1 (0.4.0.19422.1.1)</td>
<td>❌ No</td>
</tr>
<tr>
<td>Responses to the incorrect requests include the following</td>
<td colspan="2">- Status information Rejected<br>- Error description</td>
</tr>
<tr>
<td>Response to the request from a client that has no access to the timestamping service</td>
<td colspan="2">HTTP status code 403 - Forbidden</td>
</tr>
<tr>
<td>Response to the non-timestamping query</td>
<td colspan="2">HTTP status code 400 - Bad request</td>
</tr>
</tbody>
</table>



# Production Service

![Figure: Production environment setup](https://github.com/SK-EID/Timestamping/blob/7b740e2e95331610c514afdce45f42e05e9e7767/docs/images/sk_tsa_production.png)

_Figure: Production environment setup_

## SK Qualified Electronic Time Stamp

| Service URL | Signing key algorithm | TSU certificate |
|--------------|-----------|-----------|
| ht<span>tp://</span>tsa.sk.ee | ECC 256 | [SK TIMESTAMPING UNIT 2026E](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) |
| ht<span>tp://</span>tsa.sk.ee/ecc | ECC 256 | [SK TIMESTAMPING UNIT 2026E](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) |
| ht<span>tp://</span>tsa.sk.ee/rsa | RSA 4096 | [SK TIMESTAMPING UNIT 2026R](https://www.skidsolutions.eu/resources/certificates/#TSA-certificates) |
> All endpoints are also available via HTTPS.

CA chain certificates can be found in [SK repository](https://www.skidsolutions.eu/resources/certificates/).

**Note**: SK Qualified Electronic Time Stamp service certificates are included in the [eIDAS Trusted Services List](https://sr.riik.ee/en/trusted-list/).


## SK Electronic Time Stamp (RFC 3161)

**NB!** Electronic Time Stamp is based on [General Terms of Subscriber
Agreement, Annex 2](https://www.skidsolutions.eu/wp-content/uploads/2026/12/Annex_2_General_Terms_of_Subscriber_Agreement.pdf).

| Service URL | Signing key algorithm | TSU certificate |
|--------------|-----------|-----------|
| ht<span>tp://</span>tsa.sk.ee/pqc | ML-DSA-65 | [SK TIMESTAMPING UNIT PQC 2027](http://c.sk.ee/SK_TIMESTAMPING_UNIT_PQC_2027.pem.crt) |

> Available also via HTTPS.

*PQC CA (intermediate and root) certificates:
<br>[SK TSA CA PQC 2026](http://c.sk.ee/SK_TSA_CA_PQC_2026.pem.crt)
<br>[SK ROOT PQC G0](http://c.sk.ee/SK_ROOT_PQC_G0.pem.crt)


***
# Demo Service

![Figure: Demo environment setup](https://github.com/SK-EID/Timestamping/blob/7b740e2e95331610c514afdce45f42e05e9e7767/docs/images/sk_tsa_demo.png)

_Figure: Demo environment setup_

You can visually test how the service works at [https://timestamping.demo.sk.ee/](https://timestamping.demo.sk.ee/)

| Service URL | Signing key algorithm | TSU certificate |
|--------------|-----------|-----------|
| ht<span>tp://</span>tsa.demo.sk.ee/tsa | ECC 256 | [DEMO SK TIMESTAMPING UNIT 2025E](https://c.sk.ee/DEMO_SK_TIMESTAMPING_UNIT_2025E.der.crt) |
| ht<span>tp://</span>tsa.demo.sk.ee/tsaecc | ECC 256 | [DEMO SK TIMESTAMPING UNIT 2025E](https://c.sk.ee/DEMO_SK_TIMESTAMPING_UNIT_2025E.der.crt) |
| ht<span>tp://</span>tsa.demo.sk.ee/tsarsa | RSA 4096 | [DEMO SK TIMESTAMPING UNIT 2025R](https://c.sk.ee/DEMO_SK_TIMESTAMPING_UNIT_2025R.der.crt) |
| ht<span>tp://</span>tsa.demo.sk.ee/tsapqc | ML-DSA-65 | [TEST of SK TIMESTAMPING UNIT PQC 2026](http://c.sk.ee/TEST_of_SK_TIMESTAMPING_UNIT_PQC_2026.der.crt) |
> All endpoints available also via HTTPS.

**Note:** Demo service certificates are included in the [eIDAS TEST Trusted Services List](https://open-eid.github.io/test-TL/EE_T.xml).

*Test PQC CA (intermediate and root) certificates:
<br>[TEST of SK TSA CA PQC 2026](http://c.sk.ee/TEST_of_SK_TSA_CA_PQC_2026.der.crt)
<br>[TEST of SK ROOT PQC G1](http://c.sk.ee/TEST_SK_ROOT_PQC_G1.der.crt)