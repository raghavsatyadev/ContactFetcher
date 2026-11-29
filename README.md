<div align="center">

# 📇 ContactFetcher

**A lightweight Android library for reading device contacts — including multiple phone numbers and email addresses per contact.**

[![Platform](https://img.shields.io/badge/Platform-Android%20(API%2016%2B)-0f766e?style=flat-square)](#usage)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](LICENSE)

</div>

---

## What It Does

- Fetches every contact on the device with their names, all phone numbers, and all email addresses in one callback-based call.
- Handles runtime contact permission prompts cleanly without boilerplate.

## Usage

```java
ContactFetcher.getContacts(this, new ContactListener<Contact>() {
    @Override
    public void onNext(Contact contact) {
        // Add contact to your list
    }

    @Override
    public void onError(Throwable error) {
        // Handle error
    }

    @Override
    public void onComplete() {
        // Done loading contacts
    }
});
```

Forward the permission result from your Activity:

```java
@Override
public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
    ContactFetcher.resolvePermissionResult(this, requestCode, permissions, grantResults);
}
```

Inspired by [UlrichRaab/rx-contacts](https://github.com/UlrichRaab/rx-contacts).

---

## Support

<div align="center">

<a href="https://raghavsatyadev.github.io/donate/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raghavsatyadev.github.io/donate/card-dark.png">
    <img src="https://raghavsatyadev.github.io/donate/card-light.png" width="720" alt="Support my work: scan the QR or copy the UPI ID satyadev@goaxb">
  </picture>
</a>

</div>

```text
satyadev@goaxb
```

<div align="center">

Outside India:

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor_on-GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/raghavsatyadev)

</div>

## License

Licensed under the [MIT License](LICENSE).
