# Remote Code Execution in a Consumer Mobile Camera Robot — Initial Public Summary

- Published: 2026-12-09 / Public summary. Technical details and reproduction steps are not included.
- Affected product: Enabot Ebo Max (consumer mobile home camera robot). Confirmed on two 2026 firmware builds.
- Vendor notification: Sent. No response to date.
- Planned disclosure date: 2026-12-15. This will be published if no response is received by that date.

## 1. Summary

Arbitrary code can be executed with root privileges over the internet, without any interaction from the device owner. 
The victim's account and password are not required, nor is network proximity or physical access to the device. 
No click, approval, or installation by the victim is involved.

## 2. Impact

- Live video and audio access
- Control of device motion, including driving, rotation, and speech output
- Transfer of the device to an attacker's account, cutting off the original owner's control
- Re-establishment by the same means after a device reboot or network reconnection
- Applicable to large-scale attempts

## 3. Scope of Confirmation

The following was carried through to completion on a production device against the live service. It is not an estimate or a theoretical possibility.

- Root-privilege code execution on a real device — **confirmed**
- Reproduced after a reboot, and after network disconnection and reconnection — **confirmed**
- Full chain reproduced on a device normally registered to its original owner — **confirmed**
- Live video access and device movement without any owner interaction — **confirmed**

A brute-force step is required, but it falls well within a feasible range.

## 4. Applicability to Other Models — Unverified

This was not tested, but we assess that the same trigger is structurally likely to apply across all of this vendor's models. 
The underlying problem is not specific to a single model.

## 5. Test Environment

Testing was limited to a device purchased and owned by the researchers and to the researchers' own accounts. 
No third party's device, account, or registration data was targeted.

## 6. Recommendation

Power the device off.
