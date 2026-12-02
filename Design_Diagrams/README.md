# Veer Design Documents (D0, D1, D2)

Team: Grady Algire, Brady Cooper, Briar Elliot, Dominic Rowland, Aiden Ward.
Advisor: Dr. Jillian Aurisano.

The full report is the [repository README](../README.md). The [Technical Specification](../Requirements/Technical_Specification.md) consolidates these designs and is the current version where they differ.

| File | What it is |
| --- | --- |
| [D0_High_Level_Design.pdf](D0_High_Level_Design.pdf) ([docx](D0_High_Level_Design.docx)) | D0: components C1 to C4, externals E1 to E4, interfaces I1 to I9, decisions D01 to D10 |
| [D0_Block_Diagram.png](D0_Block_Diagram.png) ([drawio](D0_Block_Diagram.drawio)) | D0 block diagram |
| [D0_Data_Flow.png](D0_Data_Flow.png) ([drawio](D0_Data_Flow.drawio)) | D0 data flow diagram |
| [D0_Usage_Flow.png](D0_Usage_Flow.png) ([drawio](D0_Usage_Flow.drawio)) | D0 usage flow diagram |
| [D1_Detailed_Design_Source.pdf](D1_Detailed_Design_Source.pdf) ([docx](D1_Detailed_Design_Source.docx)) | D1: C2 Speech Understanding and C3 Route Planning data model, algorithms, contracts, and stack |
| [D2_Detailed_Design.pdf](D2_Detailed_Design.pdf) ([docx](D2_Detailed_Design.docx)) | D2: C1 trip state machine, C4 Usage Monitor, glue components, edge cases EC-01 to EC-34 |
| [Peer_Review_Notes.md](Peer_Review_Notes.md) | D2 peer review notes and fixes |

Approval policy: the driver must say "okay." The approved route goes live within 3 seconds after "okay" ends. Silence leaves the route unchanged (decision D07).

The `.drawio` files open in [diagrams.net](https://app.diagrams.net). PNG figures match the PDFs.
