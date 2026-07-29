# Azure VNet & VM Deployment

Hands-on deployment of a secured Azure Virtual Network and Windows VM, 
built as part of AZ-104 exam preparation.

## Architecture
- **Region:** East US 2
- **VNet:** `lab-session-vn` — 10.0.0.0/24 with VNet encryption enabled
- **VM:** Windows Server 2025 Datacenter, Standard_D2s_v3 (2 vCPU, 8 GiB)
- **Security type:** Trusted launch (Secure Boot + vTPM enabled)
- **Networking:** NSG with RDP (3389) allowed for testing access
- **Availability:** No infrastructure redundancy (single-instance lab VM)

## Troubleshooting Log

This deployment surfaced several real-world Azure for Students subscription 
constraints, resolved through systematic diagnosis:

1. **`NotAvailableForSubscription`** — Standard_D2s_v3 and B-series sizes 
   initially failed in East US. Root cause: Azure for Students subscriptions 
   restrict which regions can be used regardless of VM size.
2. **`RequestDisallowedByAzure`** — West US was outright blocked at the 
   subscription policy level ("best available regions" enforcement).
3. **Zone availability** — Even after fixing the region, some sizes returned 
   "not available in zone 1" — resolved by switching Availability options 
   to "No infrastructure redundancy required."
4. **Resolution** — Switching region to **East US 2** cleared all three 
   issues simultaneously; validation passed on first retry.

## Key Takeaway
Azure for Students subscriptions enforce region-level allowlists that aren't 
always obvious from the error message alone. When a VM size shows 
"Size not available," check the **region** first — not just VM family or 
availability zone settings — since subscription-tier region restrictions 
override both.

## Screenshots
See `/screenshots` for the full deployment walkthrough, including the 
VNet creation, address space overlap warning, and final running VM.
