# AeroBottle Operational Review (Practical assignment for AWS supply chain specialist track)

An investigation into late deliveries and invoice disputes affecting the AeroBottle product family, based on operational records from Monday 08:00 to Thursday 18:00.

## Goal

Work out what happened across procurement, warehouse, transportation, and enterprise systems (ERP, WMS, TMS). Find where execution first diverged from plan. Separate acceptable system synchronization delays from genuine operational failures, and recommend fixes.

## Files

| File | Purpose |
|---|---|
| `Project_Evidence_Packet.pdf` | Source evidence: 15 records (purchase order, ASN, receipts, inventory, orders, shipments, tracking, invoices, customer and finance logs, system timeline) |
| `Enterprise_System_Reference_Guide.pdf` | Reference guide provides a high-level overview of the three enterprise systems used throughout the AeroBottle case |
| `Workflow Reference Diagram.pdf` | Illustrates the expected flow of materials, information, and system updates across the three enterprise systems |
| `Operational_Review_Report_Template.docx` | Required report structure |
| `Operational_Review_Report.pdf` | Completed report  |


## Report structure

1. **Workflow interpretation:** how materials and information moved from supplier to customer
2. **Cross-system validation findings:** records compared, evidence used, and whether each discrepancy is a sync delay or a true failure
3. **Prioritized operational risks:** ranked by business impact
4. **Corrective recommendations:** each tied to an identified issue

## Key findings

- **Earliest internal breakdown:** at 11:32 Tuesday, ERP marked all 900 received kits as available although 300 had no putaway confirmation. ERP then allocated 990 units, and WMS could pick only 600.
- **Second failure:** WMS closed shipment SH-90218 without load confirmation after a carrier rejection, delaying departure about 14 hours.
- **Supplier split:** the order was split into 900 and 300 kits, and Shipment A arrived 1 h 52 min late.
- **Acceptable sync delays:** the late supplier confirmation, goods receipt posting, and proof-of-delivery updates.
- **Downstream effects:** Summit Outdoor was short 130 units, Alpine Direct was unfilled, and the invoice disputes follow from these shortages.

## Limitations

- The packet does not link shipments to sales orders. Mapping SH-90218 to SO-18463 is an inference.
- The putaway log has no timestamps. The 13:00 inventory snapshot is what shows the ERP/WMS gap persisted.
- No receipt of Shipment B and no delivery event for SH-90218 after Wednesday 15:20 appear in the packet.


