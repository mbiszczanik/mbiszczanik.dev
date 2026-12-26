---
title: "Azure Deployment Stacks: adopt now or compensate?"
description: "Deployment Stacks can delete what leaves your template and block changes made outside it. Those are two separate switches. Here is how to decide which one your platform needs."
author: "Marcin Biszczanik"
pubDate: "2026-12-30"
ogEyebrow: "Deployment Stacks · Bicep"
tags: ["azure", "bicep", "deployment-stacks", "governance", "architecture"]
---

If you are building a new Azure platform on tooling that already uses Deployment Stacks, adopt them, and treat deletion and protection as two separate decisions. If you run an existing platform on ordinary Bicep deployments, you can wait, as long as you compensate: other controls must cover the same risks, and they must actually be running.

The mistake to avoid sits between those two: assuming that because you deploy through stacks, your platform is protected. By default in the Azure landing zone accelerator, Microsoft's ready-made templates and pipelines for a governed Azure foundation, it is not.

**Source review: 26 December 2026.** The facts come from Microsoft's documentation and the accelerator's source code. The section on a real rollout comes from two platform layers I deployed as stacks, first by hand and later through custom pipelines, not through the accelerator. The recommendations are my own judgment. It extends my public decision record [ADR-0002](https://github.com/mbiszczanik/azure-architecture-decisions/blob/main/adr/0002-deployment-stacks-adopt-or-compensate.md).

## What do Deployment Stacks add to a Bicep deployment?

They remember what they deployed. An ordinary Bicep deployment in the default mode creates and updates resources, then forgets about them. Remove a resource from the template and it stays in Azure. A [deployment stack](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks) keeps a list of the resources it manages, and that list enables two different features:

- **`actionOnUnmanage`** decides what happens to a resource that leaves the template: detach it (leave it in Azure, unmanaged) or delete it.
- **Deny settings** block changes made outside the stack: nothing (`none`), deletions (`denyDelete`), or writes and deletions (`denyWriteAndDelete`).

<picture>
  <source media="(max-width: 600px)" srcset="/diagrams/deployment-stacks-adopt-or-compensate/two-switches-mobile.svg" />
  <img src="/diagrams/deployment-stacks-adopt-or-compensate/two-switches.svg" alt="A deployment stack remembers the resources it manages. That list enables two independent switches: actionOnUnmanage decides whether a resource that leaves the template is detached or deleted, and deny settings decide which outside changes are blocked. Turning on one does not turn on the other." />
</picture>

The first is about cleaning up. The second is about protection. You can switch on either one without the other, and that is where the surprise is.

## Does the landing zone accelerator protect your platform by default?

No. It turns on deletion and leaves protection off. In release v7.3.4 of the [accelerator bootstrap modules](https://github.com/Azure/accelerator-bootstrap-modules/tree/v7.3.4) (16 December 2026), in the current Bicep option (not the older `bicep-classic` or Terraform), the local script, the Azure DevOps template and the GitHub action all create stacks with these two values:

```powershell
DenySettingsMode = "None"
ActionOnUnmanage = "DeleteAll"
```

In practice:

| Event | What this configuration does |
| --- | --- |
| Someone deletes a managed resource in the portal | Nothing in the stack blocks it |
| Someone edits a managed resource in the portal | Nothing in the stack blocks it |
| A pull request removes a resource from the template | The next deployment tries to delete it. If it is a resource group, everything inside goes too |

<picture>
  <source media="(max-width: 600px)" srcset="/diagrams/deployment-stacks-adopt-or-compensate/deny-modes-mobile.svg" />
  <img src="/diagrams/deployment-stacks-adopt-or-compensate/deny-modes.svg" alt="Only denyWriteAndDelete blocks both deletions and edits made outside the stack. denyDelete blocks deletions only, and none, the accelerator default, blocks neither. What happens to a resource that leaves the template is decided by actionOnUnmanage, which the accelerator sets to delete." />
</picture>

That can be a sensible starting point. Deny settings switched on too early can block the people fixing an incident. But for subscriptions and resource groups it should be a choice your team made, not a default you discover later. At management group level there is no such choice, as the next section explains.

The preview needs the same attention. The Azure DevOps and GitHub versions run what-if as an ordinary deployment preview against the template, not as a stack preview. The local script has no preview step at all. An ordinary preview does not know what the stack manages, so do not rely on it to show what the stack will delete. [Generally available since August 2026](https://techcommunity.microsoft.com/blog/azuregovernanceandmanagementblog/now-generally-available-what-if-for-azure-deployment-stacks/4547614), the [what-if for stacks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks-what-if) does list resources to be detached or deleted. If you keep `DeleteAll`, add that preview to the approval step.

## What do deny settings not protect?

Less than the name suggests. Before you count them as a control, check these documented limits ([known issues](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks-known-issues), [deny settings](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks#protect-managed-resources)):

- **Management group scope** (the level above subscriptions, where most platform policy lives). Deny assignments, the Azure mechanism behind deny settings, are not supported there, although a management group stack can use them when it deploys to a subscription. So policy assignments your platform deploys at management group level need another control.
- **The whole resource group.** If the stack lives in a resource group and does not manage that group, someone can delete the group, and the stack goes with it. Microsoft's guidance is to deploy the stack at subscription scope and define the resource group in the template. Even then, resources in the group that the stack does not manage stay unprotected, and a managed resource can still be moved out.
- **Child resources the stack does not manage.** By default, someone can still add a security rule to a protected network security group. You have to extend deny settings to child scopes.
- **Data.** Deny settings cover management operations, not access to the data inside a storage account or key vault.

<picture>
  <source media="(max-width: 600px)" srcset="/diagrams/deployment-stacks-adopt-or-compensate/deny-scope-mobile.svg" />
  <img src="/diagrams/deployment-stacks-adopt-or-compensate/deny-scope.svg" alt="Deny settings cover only the resources a stack manages, inside a subscription. Management group scope, unmanaged resources in the same resource group, child resources the stack does not manage (by default), and data all need another control." />
</picture>

None of these is a reason to avoid stacks. They are the reason to write down which control covers which risk.

## What did I choose on a real platform?

Two stacks, with different protection. This is a simplified description.

<div style="overflow-x: auto;" role="region" aria-label="Choices in a real rollout" tabindex="0">

| Layer | Deny settings | On removal from the template | Why |
| --- | --- | --- | --- |
| Central logging and key vault, in a subscription | `denyDelete` | `detachAll` | Planned policies were expected to write monitoring settings that point to this layer. I had not tested whether the stricter mode would block them, so I left writes open |
| Policy definitions and assignments, at a management group | `none` | `detachAll` | Deny assignments are not supported there, so access control has to prevent changes and the preview can only report them |

</div>

Three things I would tell a team starting today:

- **The strictest mode is not automatically the right one.** My deployment template defaults to `denyWriteAndDelete`; this layer was a deliberate exception. Before `denyWriteAndDelete`, list every identity that legitimately writes to the layer, including the ones Azure Policy uses.
- **`detachAll` also made the pipeline safer to repeat.** Azure throttled the management group previews, so I added retries to the previews and to the deployment. Repeating a deployment is a much easier decision when it cannot delete a resource that has left the template.
- **Contributor is not enough.** That role cannot manage deny settings, so the deploying identity also got Azure Deployment Stack Owner. Contributor cannot create policy definitions or assignments either, so the policy layer needed a policy role.

The preview was the weak spot. I used an ordinary what-if, because the preview for stacks was not generally available when I first deployed these two. On the policy layer it listed around 200 property differences even when nothing had changed. More than four in five were policy version fields that exist in Azure but were not set in the template. A separate daily check compared the output with a reviewed list of known differences and failed when it found one that was not on the list.

Today I would start with the stack preview. For stacks created or updated on or after 13 August 2026 it [filters out many of these known differences](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks-what-if), though not all.

<picture>
  <source media="(max-width: 600px)" srcset="/diagrams/deployment-stacks-adopt-or-compensate/preview-noise-mobile.svg" />
  <img src="/diagrams/deployment-stacks-adopt-or-compensate/preview-noise.svg" alt="Bar chart: the noise had one main cause. Of around 200 property differences reported when nothing had changed, 83 percent were policy version fields present in Azure but not in the template, 11 percent were list entries containing those fields, and 6 percent were role assignment identities." />
</picture>

## When should you adopt, wait or mix?

It depends first on whether your deployment tooling already uses stacks.

<picture>
  <source media="(max-width: 600px)" srcset="/diagrams/deployment-stacks-adopt-or-compensate/decision-mobile.svg" />
  <img src="/diagrams/deployment-stacks-adopt-or-compensate/decision.svg" alt="Decision tree. If your deployment tooling does not already use Deployment Stacks, compensate with four running controls and set a review date. If it does, adopt stacks for the platform layer. If fast-moving application teams deploy to the same platform, mix: stacks for the platform, ordinary deployments with the four controls for applications." />
</picture>

| Your situation | Decision | First step |
| --- | --- | --- |
| Platform on tooling that already uses stacks (this decides the platform layer) | **Adopt** | Decide who approves deletions before the first production change |
| The same platform, once fast-moving application teams deploy to it | **Mix** | Keep stacks for the platform, use ordinary deployments for applications, with the controls below |
| Platform on ordinary deployments, usually an existing one | **Compensate**, and set a date to review it | Check that the controls below are running, not just planned |

Staying with your tooling's deployment model usually costs less than replacing it, which is why I default to adopting on a new platform. It is not free. In the accelerator version I checked, both stack values are fixed in the deployment scripts and shared by every scope, so a stack preview, `detachAll` or deny settings for one layer all mean a change to those scripts that your team then maintains. For an existing platform, moving to stacks is a project of its own, planned scope by scope. Start it when cleaning up removed resources has become regular manual work, or when you are rebuilding the pipelines anyway. Mixing has a price too: two deployment models mean two sets of runbooks.

## If you wait, what has to be in place?

Four controls, in this order:

1. **Azure Policy with deny** for configurations that must never exist, whoever deploys them. It applies to your pipeline too, and it checks creates and updates, not deletions.
2. **No standing write access to production for people.** Pipelines deploy; people get time-limited access when they need it.
3. **Delete locks** on production resources. They also stop your pipeline from deleting, and they do not exist at management group level, where control 2 has to do the work. Someone with permission to manage locks can remove one first, so this control depends on control 2 everywhere.
4. **A scheduled what-if with an owner.** Someone reads the result and decides whether to revert the change or bring it into code.

<picture>
  <source media="(max-width: 600px)" srcset="/diagrams/deployment-stacks-adopt-or-compensate/compensating-controls-mobile.svg" />
  <img src="/diagrams/deployment-stacks-adopt-or-compensate/compensating-controls.svg" alt="Each control covers a different risk. Policy deny blocks forbidden settings and some portal edits, no standing access limits edits and deletions, delete locks block deletions, and a scheduled what-if can detect both. None of the four cleans up resources removed from code." />
</picture>

Be honest about what this set does not cover. Policy denies only the cases somebody thought of. Nothing in the list cleans up resources that were removed from code, so that stays a manual task.

## If you adopt, in what order should you switch things on?

Protection first, deletion last. On the platform described above I used `detachAll` from step 1, an approval after the preview as in step 2 (with the ordinary what-if), and `denyDelete` from step 4. The rest is my recommendation from Microsoft's documentation, not something I ran there.

<picture>
  <source media="(max-width: 600px)" srcset="/diagrams/deployment-stacks-adopt-or-compensate/adoption-steps-mobile.svg" />
  <img src="/diagrams/deployment-stacks-adopt-or-compensate/adoption-steps.svg" alt="Six steps with deletion last: start with detachAll, name who approves deletions, prepare emergency access, turn on denyDelete on one stable layer, block writes after the emergency access test, then turn on deletion layer by layer." />
</picture>

1. **Start with `detachAll`** if you can. A resource removed from the template by mistake then becomes unmanaged, not deleted. The price is that it stays in Azure, no longer protected by the stack, until someone removes it. The accelerator sets `DeleteAll` in its scripts, so either change that value and maintain the change yourself, or finish step 2 before the first production change. Steps 2, 4, 5 and 6 also need changes to those scripts.
2. **Name the person who approves deletions** and show them the stack preview, not only the code change.
3. **Prepare emergency access first.** Up to five principals (users, groups or application identities) can be excluded from deny settings, so exclude groups rather than individuals.
4. **Turn on `denyDelete`** for a layer that changes rarely, and test the emergency access there. In my rollout, central logging and the key vault were the only layer with deny settings. The deploying identity needs the Azure Deployment Stack Owner role or equivalent permissions.
5. **Move to `denyWriteAndDelete`** only after that test has worked.
6. **Turn on deletion last, layer by layer,** once the stack preview is part of the approval and someone has reviewed what was detached so far. Until then, cleaning up is still manual work.

Stacks can also help you find manual changes. For stacks created or updated on or after 13 August 2026, Microsoft documents using stack what-if to [investigate configuration drift](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deployment-stacks-what-if#use-what-if-to-investigate-configuration-drift): run it with the same template, parameters and settings, and it reports differences to confirm against the live resource. It is a check at one point in time, it can miss changes, and it does not say who made them.

## How do you check your own platform?

Ask your team three questions:

1. If someone removes a resource from the template today, is it deleted, and who sees that before it happens?
2. If someone deletes a production resource in the portal today, what stops them?
3. Who can get past that in an emergency, and when was it last tested?

If the answers are "I would have to check", that is the work to do first, with or without stacks.

To see the accelerator's current defaults yourself:

```bash
gh api repos/Azure/accelerator-bootstrap-modules/contents/alz/local/scripts-bicep/bicep-deploy.ps1 \
  -H "Accept: application/vnd.github.raw" | grep -E "DenySettingsMode|ActionOnUnmanage"
```

If the output differs from what is written here, trust the output.

## The short version

- **Stacks have two switches.** Deletion and protection are separate decisions.
- **The accelerator turns on deletion and leaves protection off.** Know that before your first cleanup pull request.
- **Tooling that already uses stacks:** adopt, and widen protection step by step.
- **Ordinary deployments:** waiting is fine if the replacement controls are running.
- **Either way:** name the person who approves deletions.

---

I'm Marcin Biszczanik, a Cloud and Platform Consultant (AZ-305) writing about the decisions behind Azure platform work. The decision record behind this article, with the pros and cons of each option, is [ADR-0002](https://github.com/mbiszczanik/azure-architecture-decisions/blob/main/adr/0002-deployment-stacks-adopt-or-compensate.md). For the choice that comes before this one, see [which landing zone implementation to build on](/blog/choose-landing-zone-bicep/). If your team already runs stacks, tell me on [LinkedIn](https://www.linkedin.com/in/marcin-biszczanik/) which deny mode you settled on, and why.
