# Who should be able to change a refund record?

**Windows access control · Design and test plan · 17 December 2026**

This is a practice exercise for an isolated Windows lab. All names are examples. I have written the expected results in advance and left every check marked **Not run**.

The shop’s finance team needs to update draft refunds. A reviewer needs to check the amounts without editing them. Order handlers need the status in the shop portal, but the finance folder contains more information than they need.

## Permissions I would propose

For a local NTFS folder named `Refunds-Lab`, I would agree the duties with the finance owner before making a change. I would use three standard test accounts and a dummy file created by the lab administrator. No customer details are needed.

| Test role | Folder access | Reason |
| --- | --- | --- |
| Finance editor | Modify | Create, correct and delete drafts. If deletion is outside the role, narrow the rights before proceeding. |
| Reviewer | Read | Check an existing record without changing it. |
| Order handler | No grant | Use the portal for status enquiries. Check other groups for unintended access. |

## Change plan

1. Record the current permissions and group memberships. Confirm there is a separate administrator account that can restore the lab folder. Keep system and administrator access intact.
2. In **Properties → Security → Advanced**, check which entries come from the parent folder. If a broad parent grant would extend to the test data, choose an appropriately restricted lab location before continuing.
3. Assign the agreed permissions to the finance and reviewer groups. Check **Effective Access** for each test identity, including membership of other groups. I would avoid a blanket Deny entry because someone may legitimately belong to more than one group.
4. Use fresh sign-ins for the checks below. A local test covers NTFS only. A network share would also need a separate check through the shared path.

## Verification record

| ID | Test with disposable data | Expected result | Status |
| --- | --- | --- | --- |
| W1 | Editor opens and saves a correction to the sample draft | New value remains after reopening | Not run |
| W2 | Editor creates and removes a disposable draft | Both actions succeed | Not run |
| W3 | Reviewer opens the administrator’s sample | Contents visible | Not run |
| W4 | Reviewer tries to save a change to that sample | Save blocked and original value unchanged | Not run |
| W5 | Order handler tries to open the sample by its known path | File contents inaccessible | Not run |
| W6 | Editor attempts to change permissions on the administrator-owned folder | Permission change blocked | Not run |

**If W5 fails**, I would check inherited entries and overlapping groups before adding another rule. Simply removing the order handler’s name would leave any group grant in place. If an approved task stops working, I would pause the change, restore the recorded lab configuration and repeat the checks after correction.

For each check I would record the role, expected and actual result, time, evidence reference and reviewer. The underlying question is the same as in the [shop access report](online-shop-access-finding.md). Can people still do their jobs while the extra privileges are removed?

[Microsoft Learn on Windows access control](https://learn.microsoft.com/windows/security/identity-protection/access-control/access-control) · [Portfolio](../README.md)
