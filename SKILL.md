---
name: itam-playbook
description: >-
  Build a free IT Asset Management (ITAM) module on Semantius. Use for
  requests to build an ITAM, IT asset inventory, asset lifecycle or asset
  tracking system, in any wording. Typical entities: Asset Model, Hardware
  Asset, Asset Category, Location, Manufacturer, Vendor, Asset Assignment,
  Department, Employee, Software License, Software Product, Asset Disposal,
  Asset Audit, Audit Result. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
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

- Hardware asset register. Entities: Asset Model, Hardware Asset, Asset
  Category, Location, Manufacturer, Vendor. Enums: Asset Status.
- Asset assignment. Entities: Asset Assignment, Department, Employee,
  Location. Enums: Asset Condition.

**Common:**

- Software license records. Entities: Software License, Software Product,
  Manufacturer, Vendor. Enums: License Type, Software Category.
- Retirement and disposal. Entities: Asset Disposal, Vendor. Enums: Disposal
  Method, Retirement Reason.
- Physical inventory audits. Entities: Asset Audit, Audit Result, Location.
  Enums: Asset Condition.

**Also available:**

- Discovered device matching. Entities: Discovered Device, Discovery Source.
- Accessories and consumables stock. Entities: Stock Item, Stock
  Transaction, Employee.
- Contracts and renewals. Entities: Contract, Vendor. Enums: Contract Type.
- License seat assignment. Entities: License Assignment, Employee, Software
  License, Software Product.
- Repairs and maintenance. Entities: Maintenance Record, Vendor. Enums:
  Maintenance Type.
- Signed receipt of equipment. Entities: Asset Acceptance, Asset Assignment,
  Employee.
- Asset depreciation. Entities: Depreciation Method, Asset Category.
- Data wipe records. Entities: Data Wipe Record, Vendor. Enums: Data Wipe
  Method.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Replacement planning. Entities: Asset Model, Replacement Plan,
  Replacement Plan Item.
- Equipment requests. Entities: Asset Model, Employee, Equipment Request.
- Asset relationships. Entities: Asset Relationship.
- Installed software and license compliance. Entities: Software
  Installation, Software License, Software Product.
- IT purchase orders. Entities: Asset Model, Purchase Order, Purchase
  Order Line, Vendor.
- Contract coverage per asset. Entities: Contract, Contract Coverage,
  Vendor.
- Mobile lines and plans. Entities: Employee, Mobile Line, Vendor.
- Standard equipment kits. Entities: Asset Model, Equipment Kit, Equipment
  Kit Item.
- Loaner equipment reservations. Entities: Asset Reservation, Employee.
- Signed equipment agreements. Entities: Asset Acceptance, Asset
  Assignment, Employee, Equipment Agreement.
- Disposal batches for a recycler. Entities: Asset Disposal, Disposal
  Batch, Vendor.
- License purchase history. Entities: License Purchase, Software License,
  Software Product, Vendor.
- Loss and theft reports. Entities: Employee, Loss Report.
- Equipment shipping. Entities: Employee, Equipment Shipment, Location.
- Leased equipment. Entities: Equipment Lease, Vendor.
- Software requests. Entities: Employee, Equipment Request, Software
  Product.
- Assets of several companies. Entities: Company.
- Cloud resource inventory. Entities: Cloud Resource.
- Component tracking. Entities: Component.
- Cost allocation to cost centers. Entities: Cost Allocation, Cost Center.
- Internet domain names. Entities: Internet Domain.
- IT budget tracking. Entities: IT Budget, Purchase Order, Purchase Order
  Line.
- Planned maintenance. Entities: Maintenance Plan, Maintenance Record,
  Vendor.
- Receiving deliveries. Entities: Goods Receipt, Goods Receipt Line,
  Purchase Order, Purchase Order Line, Vendor.
- Request approval in several steps. Entities: Employee, Equipment
  Request, Request Approval.
- Software usage tracking. Entities: Employee, License Assignment,
  Software License, Software Product, Software Usage.
- Stock per storeroom. Entities: Location, Stock Item, Stock Level, Stock
  Transaction.
- Lease return and buyout per device. Entities: Equipment Lease, Leased
  Asset, Vendor.
- Component installation history. Entities: Component, Component
  Installation.
- Shipments with several devices. Entities: Employee, Equipment Shipment,
  Location, Shipment Item.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- IT Service Management (Department, Employee, Location, Vendor)
- Configuration Management
- Endpoint Management
- Procurement and Accounts Payable (Company, Cost Center, Department,
  Location, Vendor)
- Fixed Asset Accounting (Company, Cost Center, Location, Vendor)
- Human Resources (Company, Cost Center, Department, Employee, Location)
- Identity and Access Management (Employee)
- Security and Vulnerability Management
- Cloud Cost Management
- Project Management

Similar products: EZO AssetSonar, Freshservice, ManageEngine AssetExplorer,
Snipe-IT, Lansweeper, InvGate Asset Management, Asset Panda.

**Notes (modeling facts the build applies):**

- Hardware Asset records the date it was placed in service (tax records).
- Hardware Asset records when it was lost or stolen and whether personal
  data on it was at risk (data breach notification laws).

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
   Replacement planning, Equipment requests, Asset relationships, Installed
   software and license compliance, IT purchase orders and 25 more. Just ask
   if you want to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Software license records,
   Retirement and disposal, Physical inventory audits), and apply any
   feature choices already named in the request. Also available features
   (Discovered device matching, Accessories and consumables stock, Contracts
   and renewals, License seat assignment, Repairs and maintenance, Signed
   receipt of equipment, Asset depreciation, Data wipe records) are included
   only when the request or questionnaire chooses them.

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
