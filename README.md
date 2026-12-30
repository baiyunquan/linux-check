# linux-check (Mainline Linux Review Mirror for OPPO CKB01 RFC v6)

- **Mainline Base**: `torvalds/linux` `master` commit `f69035c81d74357401522b7e4275fa6d7f482a85` (`Linux 7.4` / `7.5-rc1` merge window)
- **Why standalone instead of a GitHub fork**: GitHub allows only one fork per repository network per account, and `baiyunquan/linux` already occupies the `torvalds/linux` fork network (`msm8916-mainline/linux`). This repository carries the exact unmodified mainline files for all touched subsystems so diffs and full files can be inspected cleanly on GitHub Web without touching `baiyunquan/linux` or `torvalds/linux`.
- **Branches**:
  - `master`: unmodified `torvalds/linux` `f69035c` baseline files
  - `rfc-v6-dt-qcom`: Series 1 — 5 Devicetree binding & OPPO CKB01 board DTS commits
  - `rfc-v6-mhi-next`: Series 2 — 2 MHI host `platform_managed_recovery` & OPPO CKB01 commits
  - `rfc-v6-all`: All 7 commits combined for single-page diff inspection
