# Weekly Updates

Weekly narrative summaries of work activity.

---

## Week of May 25–29, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
_No pull requests this week._

### 💾 Work Summary
No activity was recorded for the week of May 25–May 29, 2026.

---

## Week of May 18–22, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
_No pull requests this week._

### 💾 Work Summary
No activity was recorded for the week of May 18–May 22, 2026.

---

## Week of May 11–15, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4919](https://github.com/NOAA-EMC/global-workflow/pull/4919) | global-workflow | HOTFIX outputs to see why wrong gh being used on Derecho | 🟣 Merged |
| [#4912](https://github.com/NOAA-EMC/global-workflow/pull/4912) | global-workflow | [hotfix] Reverse the order of discovery for gh in pipeline | 🟣 Merged |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (hotfix/debug_output_gh branch) | added debug echo outputs to fix wrong gh being used on Dercho |
| global-workflow (hotfox/gh_pipeline_discover_order branch) | revesre the order of discovery for gh in pipeline to fist pickup from ~/… · Potential fix for pull request finding |

### 💾 Work Summary
Merged two hotfix pull requests in the global-workflow repository, addressing issues with the GitHub CLI (`gh`) used in the GitLab CI pipeline. Added debug output to the `before_script` section in `.gitlab-ci.yml` to aid in troubleshooting the incorrect `gh` being utilized during the Derecho process. Reversed the discovery order for the `gh` binary to prioritize the user-local version over the system PATH. In-progress work included enhancements in the global-workflow repository, with a branch focused on adding debug echo outputs and another aimed at adjusting the discovery order for the `gh` binary to ensure the correct version is used. Reviewed and commented on pull requests [#4912](https://github.com/NOAA-EMC/global-workflow/pull/4912) and [#4864](https://github.com/NOAA-EMC/global-workflow/pull/4864).

---

## Week of May 4–8, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
_No pull requests this week._

### 💾 Work Summary
Reviewed PR [#4901](https://github.com/NOAA-EMC/global-workflow/pull/4901) in the global-workflow repository, which proposed adding a button to auto-launch CI on GitLab for Derecho. Provided feedback on implementation details and usability considerations to enhance the user experience. Engaged in discussions regarding the integration of CI features, emphasizing the importance of seamless workflows for developers. Contributed to refining the approach to ensure alignment with project standards and best practices.

---

## Week of April 27–1, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4865](https://github.com/NOAA-EMC/global-workflow/pull/4865) | global-workflow | Hotfix pipeline clone pr | 🟣 Merged |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (fix/pipeline_clone_pr branch) | CI: pin branch upstream to NOAA-EMC after gh pr checkout · CI: shorten workaround comment block |

### 💾 Work Summary
Merged [#4865](https://github.com/NOAA-EMC/global-workflow/pull/4865) in global-workflow, addressing intermittent GitLab CI build failures related to `git submodule update --init --recursive`. Worked on the branch global-workflow/fix/pipeline_clone_pr, focusing on pinning the upstream branch to NOAA-EMC after executing `gh pr checkout` and shortening the workaround comment block. Reviewed and approved [#4873]() in global-workflow, while providing comments on [#4856](https://github.com/NOAA-EMC/global-workflow/pull/4856), which aimed to reduce debug output from the logit decorator.

---

## Week of April 20–24, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#125](https://github.com/christopherwharrop/rocoto/pull/125) | rocoto | Feature/dryrun nodaemon final | 🟣 Merged |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| rocoto (feature/dryrun_nodaemon_final branch) | Dryrun: log-semantics polish per PR #125 review · Update lib/workflowmgr/workflowengine.rb · reverse erroneous return suggesgted by copilot in workflowengine.rb |

### 💾 Work Summary
Merged the feature branch [#125](https://github.com/christopherwharrop/rocoto/pull/125) into develop in the rocoto repository, implementing a `--dryrun` mode for a side-effect-free workflow preview. In-progress work on the rocoto/feature/dryrun_nodaemon_final branch involved polishing log semantics based on PR #125 review feedback, updating lib/workflowmgr/workflowengine.rb, and reversing an erroneous return suggested by Copilot in workflowengine.rb. Reviewed PR [#125](https://github.com/christopherwharrop/rocoto/pull/125) and provided comments to enhance the overall implementation and address any potential issues.

---

## Week of April 13–17, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4795](https://github.com/NOAA-EMC/global-workflow/pull/4795) | global-workflow | Update HPC Account for CI/CI from fv3-cpu to hfv3gfs for Ursa | 🟣 Merged |
| [#4576](https://github.com/NOAA-EMC/global-workflow/pull/4576) | global-workflow | Gitlab documentation | 🟣 Merged |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| global-workflow (update_hpcaccount_ursa branch) | changed HPC Account for CI/CI from fv3-cpu to hfv3gfs for Ursa |

### 💾 Work Summary
Merged changes in [global-workflow] to update the default `HPC_ACCOUNT` for Ursa CI/CD from `fv3-cpu` to `hfv3gfs`, modifying the configuration in `config.ursa`. Completed the addition of comprehensive GitLab CI/CD pipeline documentation, enhancing the ReadTheDocs page for global-workflow. Continued work in the branch global-workflow/update_hpcaccount_ursa to finalize the HPC account update for Ursa. Reviewed several pull requests, including [#4793](https://github.com/NOAA-EMC/global-workflow/pull/4793) for informative error messages in err_exit calls, [#125]() for rocoto, and [#4752](https://github.com/NOAA-EMC/global-workflow/pull/4752) to eliminate wave postprocessing warnings.

---

## Week of April 6–10, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
_No pull requests this week._

### 💾 Work Summary
Worked on the [interactive_session] branch to address connectivity issues by hardcoding the IP address in both the session_runner and script_submitter subworkflows. Implemented a solution to bypass the stale PW resource cache by hardcoding the controller IP. Added pre-flight fixes for KasmVNC to ensure compatibility with OpenSSL 3.5.x and updated the workflow to point to the EIB fork. Focused on enhancing the stability and performance of the interactive session environment, ensuring a smoother user experience.

---

## Week of March 30–3, 2026
_Automatically maintained log of weekly GitHub activity._

### 🔀 Pull Requests
| # | Repository | Title | Status |
|---|------------|-------|--------|
| [#4716](https://github.com/NOAA-EMC/global-workflow/pull/4716) | global-workflow | Fix nightly rename of finial directory path | 🟣 Merged |
| [#125](https://github.com/christopherwharrop/rocoto/pull/125) | rocoto | Feature/dryrun nodaemon final | 🟢 Open |

### 🌿 Work in Progress
| Repository (branch) | Work Description |
|---------------------|------------------|
| rocoto (feature/dryrun_nodaemon_final branch) | Address PR review: make dryrun truly side-effect-free · restored arg parcing for --dryrun · two more PR suggestions for hardinging dryrun option state |

### 💾 Work Summary
Merged [#4716](https://github.com/NOAA-EMC/global-workflow/pull/4716) in global-workflow, fixing the nightly rename of the final directory path. Continued work on the branch rocoto/feature/dryrun_nodaemon_final in rocoto, addressing PR review comments to ensure the `--dryrun` mode is truly side-effect-free, restoring argument parsing for `--dryrun`, and implementing additional suggestions for hardening the dryrun option state. Added a smoke test runner with PASS/FAIL reporting to enhance testing capabilities. Reviewed [#125](https://github.com/christopherwharrop/rocoto/pull/125) in rocoto, providing comments to guide further development.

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
