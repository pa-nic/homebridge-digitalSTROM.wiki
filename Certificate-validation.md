# Certificate validation (optional)

This is an _optional_ setting allowing homebridge to validate the dSS self signed certificate by comparing the SHA-256 fingerprints.
If you do not need/want this, just leave the field as it is (default/empty).

By default, the plugin establishes a secure connection to the dSS server using https but does not check the self signed certificate of the server.

## Enable the validation check

Provide the SHA-256 of your dSS server certificate.
The following **formats** are **allowed** (lower/upper/mixed case):
```
# Default
7274BAD7A7D9E42A992F7D417050F8324712C6E2E7R344EDAD53D54B9BF6295B

# Separated by colon
72:74:BA:D7:A7:D9:E4:2A:99:2F:7D:41:70:50:F8:32:47:12:C6:E2:E7:R3:44:ED:AD:53:D5:4B:9B:F6:29:5B

# Separated by dash
72-74-BA-D7-A7-D9-E4-2A-99-2F-7D-41-70-50-F8-32-47-12-C6-E2-E7-R3-44-ED-AD-53-D5-4B-9B-F6-29-5B

# Separated by spaces
72 74 BA D7 A7 D9 E4 2A 99 2F 7D 41 70 50 F8 32 47 12 C6 E2 E7 R3 44 ED AD 53 D5 4B 9B F6 29 5B
```


## Example getting the SHA-256 fingerprint using Firefox

1. Open the web interface of your dSS.
2. Click the lock icon in the address bar.
3. Click `Connection not secure`.
4. Click `More information`.
5. Click `View Certificate`.
6. Copy the SHA-256 fingerprint

![step1_en](https://github.com/user-attachments/assets/a2191947-156a-48f0-81d2-48b8a3f820ea)
![step2_en](https://github.com/user-attachments/assets/5dd30c40-e047-4c5c-aad0-1a73ad8c747c)
![step3_en](https://github.com/user-attachments/assets/39eb1d28-4835-4c91-93c0-1a92c62449a7)
![step4_en](https://github.com/user-attachments/assets/bae99438-d268-490c-a2f1-baccb5e5b6e4)

