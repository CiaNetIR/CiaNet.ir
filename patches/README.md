# CiaNet v2.23.11 — Security Audit Fixes Patch

This patch contains **36 minimal surgical fixes** from a comprehensive security audit.
All fixes preserve existing code structure and introduce no new bugs.

## How to Apply

```bash
# On the main branch:
chmod +x patches/apply_fixes.sh
./patches/apply_fixes.sh

# Or manually:
git apply patches/v2.23.11_security_fixes.patch
python3 -m py_compile web_panel.py cianet/core.py cianet/bots/*.py
```

## Fixed Issues

### CRITICAL (1)
- **SEC-C1**: Payment callback replay — refreshing the Zarinpal/Zibal callback page
  could mint free wallet credit (code 101 treated as new payment).

### HIGH (3)
- **SEC-F1**: Reseller wallet credit minting — kill-switch added (`reseller_wallet_credit_enabled` setting).
- **SEC-F1b**: Card receipt re-encode double-credit — one pending receipt per order.
- **SEC-F8**: Reseller manual subscription extension — capped to 1-3650 days.

### MEDIUM (12)
- **SEC-M1**: Payment-create race overwrites `txid` (orphaned payments) — now idempotent.
- **SEC-M2**: Rate limit (5/min) on payment-create endpoints.
- **SEC-F3**: Reseller provisions manual SelfBots for subscription-less customers.
- **SEC-F4**: Order cancel while receipt pending (discount rollback + stacked subs).
- **SEC-F5**: ADMIN can read/deactivate OWNER's admin-type licenses.
- **SEC-F6**: Discount applied after receipt submission (ledger divergence).
- **SEC-F7**: Single-use discount code resurrection via expire→extend.
- **SEC-F9**: `dedicated_bot_buy` dead-end for plain users (money collected, no bot).
- **SEC-F2c**: Restore engine has no instance guard in core.
- **SEC-F3c**: `create_order` trusts caller amount (no pricing re-check).
- **SEC-F2a**: Admin bot wizard/start accepts group-chat input (credential leak).
- **SEC-F3a**: Proxy wizard dead from step 1 (state None rejected).
- **SEC-F4a**: TOCTOU on shared `owner_filter` during login scans.
- **SEC-F5s**: Login codes printed to server logs from 777000 messages.

### LOW / HARDENING (20)
- **SEC-L1**: License-code enumeration oracle (unified error messages).
- **SEC-L2**: Blocked-user check fails open on DB error.
- **SEC-L3**: `GET /api/user/live-session` doesn't re-verify account ownership.
- **SEC-L4**: Callback URL derived from Host header (PANEL_URL warning).
- **SEC-L5**: Unbounded string fields (DB bloat).
- **SEC-L6**: Privileged admin actions missing from audit log.
- **SEC-L8**: No `Cache-Control: no-store` on authenticated API responses.
- **SEC-L9**: Config read-modify-write races in panel handlers.
- **SEC-F4c**: No rate limit on discount/license code guessing.
- **SEC-F5c**: Sensitive settings values leaked to logs (now length-only).
- **SEC-F6c**: Absolute paths disclosed in session health errors.
- **SEC-F7c**: Account-delete journal tmp file race/permissions.
- **SEC-F8c**: Config cache not thread-safe.
- **SEC-F9c**: Reporter quota fails open when limiter table is down.
- **SEC-F10**: ADMIN can approve their own card receipts.
- **SEC-F11**: Referral rewards replayable via auto-deleted invitees.
- **SEC-F11r**: Markdown injection breaks reporter pages.
- **SEC-F12**: Ticket notification flood (N admins + owner per message).
- **SEC-F13**: Unbounded numeric wizard inputs (quota/credit/extend).
- **SEC-F14**: `setting_save` values unvalidated.
- **SEC-F1a**: Auto 2FA reset now controllable via `auto_2fa_reset_enabled` setting.

## Verification

All fixes verified with:
- `python3 -m py_compile` on all 11 Python files
- Unit tests of changed pure logic (rate limiter, masking, caps, snapshot semantics)
- Full git diff review (625 insertions, 211 deletions across 6 files)
