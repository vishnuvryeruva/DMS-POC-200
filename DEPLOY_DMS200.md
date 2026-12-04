# Deploy the DMS-200 copy (side-by-side with SMS)

## What this copy uses

| Setting | Value |
|---|---|
| CF app name | `atp-promise-agent-dms200` |
| Destination | `MT_TRANSCEND_S4_BASIC` |
| Technical user (in destination) | `CZ5BASDMS` |
| Client | `200` |
| Label | `DMS OTC MT2 (client 200)` |

The original SMS app can keep running as `atp-promise-agent` with `MT_TRANSCEND_SMS_BASIC`.

## Deploy

```bash
cd "/Users/vishnuyeruva/Documents/OFC/JNJ_POC/SALES_DMS/Sales_DMS_POC_DMS200"
cf login -a https://api.cf.us10.hana.ondemand.com --sso   # jnj-mt-dev org/space
APP_BASIC_AUTH_USER=atp APP_BASIC_AUTH_PASSWORD='<strong password>' ./scripts/deploy-cf.sh
```

After deploy, open the **new** app URL (`atp-promise-agent-dms200...`), confirm the header shows **DMS OTC MT2 (client 200)**, then run **Test SAP connection**.

## Before expecting success on DMS 200

1. Destination `MT_TRANSCEND_S4_BASIC` exists in the same subaccount and Check Connection is green.
2. `CZ5BASDMS` can log on in client **200** (password valid in the destination).
3. Both OData V4 service groups are **published** in DMS 200 (`/IWFND/V4_ADMIN`):
   - `API_PRODUCT_AVAILY_INFO`
   - `API_AVAIL_TO_PROMISE_CHECK`
4. `CZ5BASDMS` has `S_START` for those service groups in client 200.
