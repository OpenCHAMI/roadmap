# Inventory service architecture

**Status** — Draft for community review

**Review** — [Inventory Service Architecture milestone](https://github.com/OpenCHAMI/roadmap/milestone/2)

OpenCHAMI needs a node-oriented inventory API that works for both managed HPC systems and white-box servers. It must preserve the SMD behaviors that existing services and site tools depend on during migration. This draft brings the roadmap proposals together for review. Discuss changes that affect several RFDs in the architecture PR. Use the linked RFDs for narrower decisions and record the outcome there.

## Operational identity and placement

The **Node** is the resource that a site provisions and operates. Give it a Fabrica TypeID and expose familiar selectors such as hostname, NID when assigned, and current interface identifiers. Give sites a way to explicitly retain, move, or retire an operational node when its hardware changes.

Placement is optional throughout a node's lifetime. A white-box system must be able to register and boot without a rack, slot, or xname. Where a site knows placement, it can populate structured location fields, including a site-scoped `location.xname`. The current assignment and its provenance should be queryable. A lookup scoped to a location should distinguish a vacant slot, an unknown assignment, and an ambiguous match where the available data supports that distinction.

For a placement-bound HPC deployment, a board swap can preserve the operational node and scheduler name while replacing its observed hardware identity. A site that tracks nodes with their machines can choose a different operational policy. Hardware trust, enrollment, hardware identifiers, and observations stay with the relevant hardware. Define the moves and replacements explicitly before automating them. [SMD replacement and identity, RFD #134](https://github.com/OpenCHAMI/roadmap/issues/134)

## Native API and ownership

| Area | Proposed contract |
| --- | --- |
| Node reads | Read by TypeID. Support efficient filtered and bulk reads for names, site-scoped placement, and interface owners. Return node, interfaces, groups, and optional source references together for boot consumers. |
| Operator metadata | Inventory owns group membership and the labels and annotations on nodes and groups. Keep group defaults and per-node overrides separately addressable. Metadata-service owns templates and preserves existing cloud-init metadata paths, including the keys exposed by #101. The template chooses precedence. |
| Profiles | Boot-service and metadata-service keep their operational resources. The NodeSets and ProfileBindings proposal should compose inventory facts without duplicating ownership of them. |
| Extended attributes | Preserve JSON types and source provenance in namespaced attributes. Use typed fields for common filters. Keep operator edits and discovery observations distinguishable and define which metadata is visible to boot clients. |

[Inventory model, RFD #112](https://github.com/OpenCHAMI/roadmap/issues/112) · [Profiles and the Node API, RFD #121](https://github.com/OpenCHAMI/roadmap/issues/121) · [Metadata-service #101](https://github.com/OpenCHAMI/metadata-service/pull/101)

## Network identifiers and addresses

Model Ethernet and IP over InfiniBand explicitly. Keep a stable port identifier, observed operating-system interface name, and link-layer address separate. For IPoIB, preserve the full link-layer value where observed and retain a port GUID, P_Key, or network identifier when relevant. Later observations may supply information unavailable through the BMC. Support multiple IPv4 and IPv6 addresses with prefixes and applicable network or interface scope. For address-owner queries, qualify link-local addresses by interface and surface ambiguous results explicitly.

Inventory supplies node and interface identifiers and filtered results to existing network and fabric tools. Those tools own connectivity maps. Slurm can continue consuming the existing map output. Switch graphs and scheduler exporters are outside inventory scope. An optional NetBox adapter can compare inventory facts asynchronously, subject to ownership rules at the site. [IPoIB and IPv6, RFD #115](https://github.com/OpenCHAMI/roadmap/issues/115) · [IPoIB addressing](https://www.rfc-editor.org/rfc/rfc4391.html) · [IPv6 scoped addressing](https://www.rfc-editor.org/rfc/rfc4007.html)

## Discovery and optional FRU tracking

Inventory must work without fru-tracker. Site manifests or normalized imports can supply nodes, placement when known, and network identifiers. When fru-tracker is deployed, Redfish or host observations such as `lspci` go to fru-tracker. Normalized node facts and optional source references flow one way into operational inventory. Detailed FRU history remains with the tracker. Inventory reads continue during tracker downtime. Partial snapshots must not remove data simply by omission, and retries must be safe.

Normalize vendor-specific observations at the collector boundary. Preserve useful OEM attributes and unknown types, and qualify relative Redfish URI fallback identifiers by the controller or management endpoint during reconciliation. Test two controllers that both expose `/redfish/v1/Systems/1` before relying on the import for mixed-vendor deployments. [Hardware matching, RFD #122](https://github.com/OpenCHAMI/roadmap/issues/122) · [Redfish strategy, RFD #123](https://github.com/OpenCHAMI/roadmap/issues/123)

## Compatibility, implementation choice, and migration

Start with one Fabrica-backed inventory model and a separately testable SMD adapter. Use the existing inventory-service and its comparison harness where that demonstrably speeds integration. Compare extending its core with starting a clean native core and reusing the harness and selected handlers. Both options must preserve one authority for writes. Evaluate operational and maintenance cost before deciding how to package the adapter.

An inventory-service probe found that Ethernet interface queries filtered by IP address or component ID returned unfiltered results and that lookup by NID returned 404. Those are concrete starting tests. Capture the exact requests from existing fabric-map and DHCP tooling, including selector combinations and response shapes, before defining coverage. With equivalent input, run the same fabric-map tool against both backends and compare its output. Check metadata-service, boot-service, DHCP, console, and power callers against the paths each uses. Qualify authentication and write behavior separately. [SMD comparison harness](https://github.com/OpenCHAMI/inventory-service/blob/133caa6f76d0ff7bd67aa82bc424e96d69690cf7/Makefile#L162-L176) · [Boot-service lookups](https://github.com/OpenCHAMI/boot-service/blob/277303d5610bddc091f209fd51d6c339a5dc36f5/pkg/clients/hsm/client.go#L505-L520)

Keep SMD authoritative for writes during shadow testing. Permit a reader to return to SMD by configuration while inventory is synchronized. Before moving writers, qualify replay and recovery for changes made after cutover and agree which legacy writes each supported deployment needs.

## First implementation slice after review

1. Load a LANL-style fixture with placement and a white-box fixture without xnames, with fru-tracker disabled.
2. Exercise native Node lookups and the legacy interface and NID reads. Check dual-stack IPoIB, scoped IPv6 link-local addresses, and identifiers that arrive after initial discovery.
3. Run unchanged metadata-service and the existing fabric-map tool against equivalent SMD and inventory data. Check group defaults and per-node overrides in rendered cloud-config and compare the fabric maps. Repeat the optional fru-tracker import, with replay and mixed-vendor fixtures.
4. Demonstrate site-selected board-replacement behavior and confirm lookup ownership changes coherently. Use the same scenarios to decide how much code to reuse. Add a bounded 10,000-node query baseline after correctness is established.

### Decisions before implementation

- What operational identity and placement rules should the first supported site exercise, and who owns each selector?
- Which exact legacy queries and writes are required for the first cutover, and which caller owners will confirm parity?
- Which port identifiers and address scopes do the existing network and DHCP tools need, and which collector can supply them?
- Which observations may reach node metadata, and which annotations remain internal?

Close the design milestone when these decisions and the initial compatibility criteria are recorded and linked. Track implementation separately once those gates are agreed.
