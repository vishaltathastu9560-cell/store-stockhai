# Security Specification

## 1. Data Invariants
All data in the application is isolated by the user's email namespace. 
- A user can only access documents residing under their own `/users/{email}` namespace path.
- The path variable `{email}` must be a valid, non-empty email address string.
- All collection items (products, customers, vendors, transactions, purchases, scans) must belong to the matching email namespace.

## 2. The "Dirty Dozen" Payloads (Logical Violations Rejected by Rules)
1. **Cross-Tenant Read**: Trying to read `/users/alice@example.com/products/prod1` from a session namespace of `bob@example.com`.
2. **Cross-Tenant Write**: Writing a product document into `/users/alice@example.com/products/prod1` from bob's namespace.
3. **Empty Email Namespace Access**: Attempting to write to `/users//products/prod1`.
4. **Junk Characters Email Poisoning**: Injecting massive/long strings into the email namespace path.
5. **Global Read Attempt**: Trying to list all users from `/users`.
6. **Wildcard Write Attempt**: Trying to write outside `/users/{email}` namespace.
7. **Malformed Product Write**: Product document missing required field values.
8. **Invalid Transaction Total**: Transaction document with malformed items or negative total.
9. **Invalid Purchase Status**: Sourcing bill with unsupported status types.
10. **Orphaned Scan Event**: Attempting to create a scan under an invalid or blank namespace.
11. **Spoofed Metadata Write**: Attempting to create documents with client-controlled system configuration overrides.
12. **Malicious ID Poisoning**: Registering products with 10MB document IDs.

## 3. Test Assertion Plan
Since the application uses local email-namespaces, the security rules will enforce:
- A strict boundary ensuring that operations are only allowed under `/users/{email}/...` paths where `email` matches the namespace.
- No root-level wildcard reads or writes.
