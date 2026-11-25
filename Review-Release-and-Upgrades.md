# Review, Release and Upgrades

## Review My Changes

**Review My Changes** lists the elements changed against `xpp.git.baseBranch`, each with its best-practice and performance findings, plus a pull request summary to copy. **Show Changed Elements** lists the same elements without the checks.

## Pre-Deploy Checklist

One report that checks:

- build, best practice and performance;
- security gaps and unlabelled text;
- uncommitted changes;
- Run Snippet's scratch class left in the model.

## Upgrade Readiness

Right-click one of your models → **Upgrade Readiness**:

- uses of `[SysObsolete]` APIs, with the replacement the attribute names, and whether it will stop compiling;
- Chain of Command wrappers whose target is gone, changed signature or is no longer wrappable;
- event handlers whose class, method, delegate or table is gone;
- table, form and enum extensions whose base element, fields, field groups or controls are gone;
- collisions with other models' extensions.

![Upgrade readiness](images/upgrade-readiness.png)

**Standard Code Drift of Wrapped Methods…** compares the standard methods you wrap between two installed application versions, with diffs, so you see what Microsoft changed under your Chain of Command.

## Version drift guard (*preview*)

You get a warning when the environment runs a newer application version than your local metadata. **Update Metadata** downloads it; **Clean Up Old Application Versions…** removes old versions after a confirmation.

## Releasing

1. **Pre-Deploy Checklist**.
2. **Build Models…** for every model in the release.
3. **Create Deployment Package…**, or **Deploy Models to Environment** for a UDE.
4. The **F&O Release Manager** and **F&O Release Notes** agents can write the risk summary and user-facing notes. See [[Copilot Agents]].
