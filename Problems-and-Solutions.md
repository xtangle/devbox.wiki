## Problem: WHvSetupPartition failed: ERROR_SUCCESS (VERR_NEM_VM_CREATE_FAILED) (Hyper-V conflict)

### Solution
- RUN > CMD > bcdedit /set hypervisorlaunchtype off
- Reboot host machine.