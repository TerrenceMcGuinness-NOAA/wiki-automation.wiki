# Weekly Updates

Weekly narrative summaries of work activity.

---

## Week of March 23–27, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#124](https://github.com/christopherwharrop/rocoto/pull/124) | rocoto | Feature/dryrun nodaemon | ⬜ Draft |
| [#4716](https://github.com/NOAA-EMC/global-workflow/pull/4716) | global-workflow | Fix nightly rename of finial directory path | 🟢 Open |

### 🌿 Branch Work
| Branch | Work Description |
|--------|------------------|
| `global-workflow/fix_nightly_rename` | CI: Remove nightly workspace directory rename (#368) · Revert gitlab_documentation changes from fe77c911 |


### 💾 Work Summary
- I worked on the PR [#124](https://github.com/christopherwharrop/rocoto/pull/124) in rocoto, addressing comments and fixing the NameError crash in the daemon by adding a DRYRUN constant to the rocotoserver.  
- In the global-workflow repository, I created a new branch `global-workflow/fix_nightly_rename` to remove the nightly workspace directory rename and reverted changes from the gitlab_documentation that were causing issues.  
- I opened the issue [#4715](https://github.com/NOAA-EMC/global-workflow/issues/4715) in global-workflow to document the need for removing the nightly workspace directory rename due to a path issue.  
- I also opened issue [#368](https://github.com/TerrenceMcGuinness-NOAA/global-workflow/issues/368) in global-workflow to further address the same path issues related to the nightly workspace directory rename.  
- I reviewed and commented on PR [#4710](https://github.com/NOAA-EMC/global-workflow/pull/4710) in global-workflow, which proposed turning off the anlstat job for GSI-based experiments by default.

---
