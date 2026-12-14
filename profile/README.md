## PATANEGRA Soft

Open-source modules for Odoo Community 14.0 to 20.0. Apache 2.0. Site: [patanegra.com](https://www.patanegra.com/).

### AI inside Odoo Community

| Module | For whom |
| :--- | :--- |
| [**Chatboo**](https://github.com/patanegra-soft/pns_ai_chatboo) | Everyone. The AI chat inside Odoo: ask about your records, draw tables and charts, drop a vendor's bill and get a draft to confirm. **Start here**: installing it brings the engine. |
| [**PNS AI Engine**](https://github.com/patanegra-soft/pns_ai_mcp) | IT. Providers, agents, skills and the MCP server. Alone it serves Cursor, Claude or any MCP client. |

Install from git. Each Odoo series is a branch (`14.0`, `15.0`, `16.0`, `17.0`, `18.0`, `19.0`, `20.0`):

```bash
mkdir -p ~/odoo/pns && cd ~/odoo/pns
for r in pns_base pns_ai_mcp pns_ai_chatboo; do
  git clone -b 20.0 --depth 1 https://github.com/patanegra-soft/$r
done
```

Add each clone to `addons_path`, update the Apps list and install **Chatboo**. Details in its [Getting started](https://github.com/patanegra-soft/pns_ai_chatboo#getting-started).

### AI on the phone

| Module | For whom |
| :--- | :--- |
| [**Secretary**](https://github.com/patanegra-soft/pns_secretary) | People out of the office. A voice walkie for Odoo on the phone, served by Odoo as a web app: hold to talk, the AI answers out loud; a change waits for a person to accept it. Runs on the AI Engine. |
| [**Billables**](https://github.com/patanegra-soft/pns_bills) | The accountant. Supplier tickets photographed with Secretary or dropped as a PDF: the AI reads them and one click makes the draft vendor bill. Installing it brings Secretary and Scans. |
| [**Scans**](https://github.com/patanegra-soft/pns_scan) | Everyone who hands paper in. The register of each document: who, when, what was read and what came out of it. |

```bash
for r in pns_base pns_ai_mcp pns_secretary pns_scan pns_bills; do
  git clone -b 20.0 --depth 1 https://github.com/patanegra-soft/$r
done
```

Install **Billables** for the whole chain, or **Secretary** alone for the walkie. Details in its [Getting started](https://github.com/patanegra-soft/pns_secretary#getting-started).

### Tools

| Module | What it does |
| :--- | :--- |
| [**PNS Ribbon**](https://github.com/patanegra-soft/pns_ribbon) | Corner banner so a test database is not mistaken for production. |
| [**PNS Base**](https://github.com/patanegra-soft/pns_base) | Shared layer of the PNS modules. You install it as a dependency. |
