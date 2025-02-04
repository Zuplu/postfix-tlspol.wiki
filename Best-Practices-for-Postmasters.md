# Enhance Email Security with Longer DNS TTLs

Dear Postmasters,

To help build a more secure and reliable email ecosystem, we strongly recommend setting longer TTL values for your MX and TLSA records. This guidance applies regardless of the MTA tools or DANE/TLSA resolvers you use.

## Recommended TTL Values

- **Minimum:** 3600 seconds (1 hour)
- **Optimal:** 86400 seconds (24 hours)

## Key Security Advantages

### Increased Forgery Resistance
Longer TTLs create a stable, enduring DNS cache. This continuity makes it significantly more difficult for attackers to introduce forged records, as any tampered entry is less likely to be propagated quickly enough.

### Optimized Caching for All
Not only do higher TTLs reduce the need for frequent prefetching by specialized tools like postfix‑tlspol, but they also benefit all DNS and email servers by reducing overall DNS query load. This leads to faster, more efficient mail delivery across the World Wide Web.

## Implementation Guidelines

If you are confident in your DANE setup, please consider gradually increasing the DNS TTL values for both the MX and TLSA records.

### In Your DNS Zone Files

For example, if you use BIND, update your zone file as follows:

```
@                          IN MX   86400  mail.example.com.
_25._tcp.mail.example.com. IN TLSA 86400  3 1 1 <certificate-association-data>
```

Adjust the TTL values according to your needs while ensuring they meet or exceed the recommended minimum.

### With Managed DNS Providers

If you’re using a managed DNS service, locate the settings for your MX and TLSA records and update their TTL values to at least 3600 seconds, ideally 86400 seconds. Consult your provider’s documentation for the exact procedure.

## Conclusion

By configuring longer TTL values, you not only help tools like postfix‑tlspol operate more efficiently but also enhance the overall security of the email system. Stable, long-lasting MX and TLSA records make forgery more difficult, improve DANE trustworthiness, and ensure reliable DNS caching for both senders and recipients. We encourage all postmasters to adopt these recommendations to foster a more secure and resilient email environment.