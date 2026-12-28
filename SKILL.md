---
name: itam-playbook
description: >-
  Build a free IT Asset Management (ITAM) module on Semantius. Use for
  requests to build an ITAM, IT asset inventory, asset lifecycle or asset
  tracking system, in any wording. Typical entities: Asset Models, Assets,
  Locations, Manufacturers, Vendors, Asset Assignments, Departments,
  Employees, Software Licenses, Software Products, Asset Disposals, Contracts,
  Covered Assets, Asset Audits, Audit Results, License Assignments,
  Maintenance Records. Agent-first system of record: entities, relationships,
  roles, permissions, rules and business logic, from a data model driven by
  metadata.
---

# ITAM Playbook

Build an IT Asset Management (ITAM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Asset inventory. Entities: Asset Models, Assets, Locations, Manufacturers,
  Vendors. Enums: Asset Category.
- Asset assignments. Entities: Asset Assignments, Assets, Departments,
  Employees, Locations. Enums: Asset Condition.
- Software licenses. Entities: Software Licenses, Software Products,
  Manufacturers, Vendors. Enums: License Type, Software Category.

**Common:**

- Asset disposals. Entities: Asset Disposals, Assets, Vendors. Enums: Data
  Destruction Method, Disposal Method, Retirement Reason.
- Contracts. Entities: Contracts, Assets, Covered Assets, Vendors. Enums:
  Contract Type.
- Asset audits. Entities: Asset Audits, Audit Results, Assets, Locations.
  Enums: Asset Condition.
- License assignments. Entities: License Assignments, Assets, Employees,
  Software Licenses, Software Products.
- Maintenance records. Entities: Maintenance Records, Assets, Vendors.
  Enums: Maintenance Type.

**Also available:**

- Accessories and consumables. Entities: Stock Items, Stock Transactions,
  Employees, Locations. Enums: Stock Item Category.
- Asset requests. Entities: Asset Requests, Asset Models, Departments,
  Employees, Software Products. Enums: Asset Category.
- Equipment agreements. Entities: Agreement Signatures, Equipment
  Agreements, Asset Assignments, Employees.
- Replacement planning. Entities: Planned Replacements, Replacement Plans,
  Asset Models, Assets, Departments.
- Software installations. Entities: Software Installations, Assets, Software
  Licenses, Software Products.
- Purchase orders. Entities: Purchase Order Lines, Purchase Orders, Asset
  Models, Software Products, Vendors.
- Data wipes. Entities: Data Wipes, Assets. Enums: Data Destruction Method.
- Depreciation. Entities: Depreciation Methods, Assets.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Lost and stolen assets. Entities: Assets, Employees, Loss Reports.
- Asset shipments. Entities: Asset Shipments, Employees, Locations.
- Discovered devices. Entities: Discovered Devices.
- Mobile lines. Entities: Employees, Mobile Lines, Vendors.
- Asset relationships. Entities: Asset Relationships.
- Asset reservations. Entities: Asset Reservations, Employees.
- Equipment kits. Entities: Asset Assignments, Asset Models, Employees,
  Equipment Kits, Kit Items, Software Products.
- Cost centers. Entities: Cost Centers.
- Leases. Entities: Leases, Vendors.
- Renewal decisions. Entities: Contracts, Employees, Renewals, Software
  Licenses, Software Products, Vendors.
- Software usage. Entities: Employees, License Assignments, Software
  Licenses, Software Products, Software Usage Records.
- Disposal batches. Entities: Asset Disposals, Disposal Batches, Vendors.
- Domains and certificates. Entities: Certificates, Domain Names, Vendors.
- License purchases. Entities: License Purchases, Software Licenses,
  Software Products, Vendors.
- IT budgeting. Entities: Budget Lines, Budgets, Contracts, Departments,
  Software Licenses.
- Maintenance schedules. Entities: Maintenance Records, Maintenance
  Schedules, Vendors.
- Software versions. Entities: Software Products, Software Versions.
- Companies. Entities: Companies.
- Components. Entities: Component Installations, Components,
  Manufacturers.
- Stock by location. Entities: Locations, Stock Items, Stock Levels, Stock
  Transactions.
- Request approvals. Entities: Asset Requests, Employees, Request
  Approvals.
- Cost splitting. Entities: Cost Allocations, Cost Centers.
- Leased assets. Entities: Leased Assets, Leases, Vendors.
- Mobile plans. Entities: Employees, Mobile Lines, Mobile Plans, Vendors.
- Shipment items. Entities: Asset Shipments, Employees, Locations,
  Shipment Items.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- IT service management (Departments, Employees, Locations, Vendors)
- Configuration management
- Endpoint management
- Procurement (Companies, Cost Centers, Departments, Vendors)
- Fixed asset accounting (Companies, Cost Centers, Departments, Employees,
  Locations, Vendors)
- Human resources (Companies, Cost Centers, Departments, Employees,
  Locations)
- Identity and access management (Employees)
- Vulnerability Management

Similar products: EZO AssetSonar, Freshservice, ManageEngine AssetExplorer,
Snipe-IT, InvGate Asset Management, Lansweeper, Asset Panda.

**Notes (modeling facts the build applies):**

- Asset records the date it was placed in service (tax law).
- Asset records which kind of protected data it holds, such as customer,
  health or defense data (data security laws).
- Asset Assignment records the employee responsible for the handover (health
  privacy law).
- Asset Disposal records whether the item is hazardous waste (waste law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Employee directory sync (Departments, Employees): Bring employees and
  departments in from the company directory, such as Microsoft Entra ID or
  Google Workspace.
- Barcode and QR code labels (Assets, Audit Results): Print barcode or QR
  labels for assets and scan them with a phone or scanner.
- Endpoint management sync (Assets, Discovered Devices): Fetch devices and
  their details on a schedule from a device management tool such as
  Microsoft Intune or Jamf.
- Installed software sync (Software Installations, Software Products):
  Bring the software installed on each device from a device management or
  discovery tool regularly.
- Device discovery (Assets, Software Installations): Scan the network or
  run an agent on each device to find equipment and installed software.
- Warranty lookup (Assets): Get the warranty end date from the
  manufacturer by serial number.
- Cloud resource import (Assets): Read virtual servers and other resources
  from cloud providers such as AWS, Azure and Google Cloud into the
  inventory.
- Cloud application usage sync (License Assignments, Software Licenses,
  Software Usage Records): Bring seats, users and last sign-in dates in from
  cloud applications or the single sign-on service.
- Help desk link (Assets): Exchange assets and their users with a separate
  help desk system, so that a ticket shows the asset.
- Electronic signature at handover (Agreement Signatures): Capture the
  employee's signature when an asset is handed over.
- Software name recognition (Software Installations, Software Products):
  Match the raw names of found software to a maintained catalog with clean
  product names, publishers and end-of-support dates.
- Depreciation calculation (Assets, Depreciation Methods): Work out the
  current value of each asset on a schedule from its cost, date and rule.
- End-of-life date lookup (Asset Models, Software Products): Get the
  end-of-life and end-of-support dates of a model or software version from
  an outside source.
- Accounting export (Assets): Send new assets, their value and disposals
  to the accounting system.
- Shipment tracking (Asset Shipments): Create shipping labels and get the
  delivery status from the carrier.
- Reseller order import (Assets, Purchase Orders): Take orders and their
  devices from a reseller such as CDW into the inventory.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `itam` ("IT Asset Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Lost and stolen assets, Asset shipments, Discovered devices, Mobile
   lines, Asset relationships and 20 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Asset disposals, Contracts, Asset
   audits, License assignments, Maintenance records), and apply any feature
   choices already named in the request. Also available features
   (Accessories and consumables, Asset requests, Equipment agreements,
   Replacement planning, Software installations, Purchase orders, Data
   wipes, Depreciation) are included only when the request or questionnaire
   chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "IT Asset Management" with slug `itam`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write `itam-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
