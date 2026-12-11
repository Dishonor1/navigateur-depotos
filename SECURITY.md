# Security

## Report a problem privately

If you find a security problem in DepotOS Browser (for example a site that can read the password vault, or a way to install a fake update), **please don't open a public issue**.

Use **[Report a vulnerability](https://github.com/Dishonor1/navigateur-depotos/security/advisories/new)** instead. Only the DepotOS team can read it. Please include:

- the browser version (Menu → Settings → updates),
- your Windows version,
- the steps to make the problem happen.

We'll answer as soon as we can and credit you in the release notes if you want.

## Supported versions

Only the **latest version** gets security fixes. The browser updates itself, so most people are always on it.

The web engine (Microsoft Edge WebView2) is updated by Windows itself, separately from the browser.

## How updates are protected

- The browser only downloads updates from **this repository**. The address is written inside the program.
- Every installer comes with a `.sig` file: a **RSA‑3072 / SHA‑256 signature** made with the DepotOS private key, which never leaves the DepotOS computer and is never put on GitHub.
- Before installing, the browser checks that signature with the public key built into it. **If the signature is missing or wrong, the update is refused**, even if it comes from this repository.

The public key, so anyone can check a download:

```xml
<RSAKeyValue><Modulus>oqgTuBHmCMAbDBp6osJtCKIWNvNxN1Gpa4nQtoJIeA0nrDTGjcLAiVR3/MT2DrjGcZ8/PohT0UkpUI2RfWztRa6BwXTkB74gkMMHrxOhD9tEnb3BoTn616HqtDeoLQ3z37nLAUwAfH4DyH81uCdNhO4FXdmlFCanE1SMpWHE5zgck1XMEmlWdYa2qV3DMSqfkJG/CYmgiSp61RJlHZqDc3uuZ4HWZxpG74hjpil+HJZkKIkwVwCRvhiZNlEY8Gd7Id3yMYiB5kQ2NDXrD3BzKltaWVh8m+QEq0QSGA2MYFDqe7EWkX4LHqiX18wHSM/dSBEAygJGVg520ZqtpUtLJbiDUPVyMPcRl/cK9lzbWbCjWoDeV7ZaCQ8y++zTPVosydtcj0n1TJmrzMpLzagF9CHtB4wvHo86CCXXSzvfkP3eNFmzKRVaV8K3lj+mKOhFyAnhtMbG7n8aF4rFtrOoieBY3oPoyQzd7YgD71hQ4ZALcU40gu8dGNj3umyihKlV</Modulus><Exponent>AQAB</Exponent></RSAKeyValue>
```
