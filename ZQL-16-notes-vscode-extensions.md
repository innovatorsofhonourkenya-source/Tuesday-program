# ZQL-16 Notes — VS Code Extensions for QuFlow SDK Users

---

### References
- **[SABRE]** Li, Ding, & Xie — *Tackling the qubit mapping problem for NISQ-era quantum devices* (ASPLOS 2019), [10.1145/3297858.3304023](https://doi.org/10.1145/3297858.3304023)
- **[VQE]** Peruzzo et al. — *A variational eigenvalue solver on a photonic quantum processor* (Nat. Commun. 5, 2014), [10.1038/ncomms5213](https://doi.org/10.1038/ncomms5213)

# A. zuntenium-vscode — Core Language Extension

## Commands, Snippets & IntelliSense

The `zuntenium-vscode` extension provides:
- **QuantumCircuit snippets**: type `qc` → expands to full circuit with measurement
- **Gate hover docs**: hover over `.h(0)` → shows Hadamard matrix and diagram
- **Inline Bloch sphere**: shows state after each gate application in the gutter
- **Run circuit**: Ctrl+Shift+Q runs the selected snippet against local simulator

```json
// package.json contribution points
{
  "contributes": {
    "commands": [
      { "command": "zuntenium.runCircuit",   "title": "QuFlow: Run Circuit" },
      { "command": "zuntenium.showBloch",    "title": "QuFlow: Show Bloch Sphere" },
      { "command": "zuntenium.openSDKDocs",  "title": "QuFlow: Open SDK Docs" }
    ],
    "snippets": [
      { "language": "python", "path": "./snippets/quflow.json" }
    ]
  }
}
```

## SecretStorage for API Keys

Never store API keys in settings.json (plaintext). Always use VS Code SecretStorage:

```typescript
// src/auth.ts
import * as vscode from 'vscode';

export class QuFlowAuth {
    private static IONQ_KEY = 'zuntenium.ionq_api_key';

    static async storeKey(context: vscode.ExtensionContext, key: string) {
        await context.secrets.store(QuFlowAuth.IONQ_KEY, key);
        vscode.window.showInformationMessage('IonQ API key stored securely ✓');
    }

    static async getKey(context: vscode.ExtensionContext): Promise<string | undefined> {
        return context.secrets.get(QuFlowAuth.IONQ_KEY);
    }

    static async clearKey(context: vscode.ExtensionContext) {
        await context.secrets.delete(QuFlowAuth.IONQ_KEY);
    }
}
```

---

# B. zuntenium-predict — Code Prediction Extension

## Quantum-Aware Code Completion

`zuntenium-predict` extends VS Code IntelliSense with quantum-specific completions:
- After `qc.h(0)` → suggests `qc.cx(0, 1)` (entanglement pattern)
- After `PassManager([` → shows valid pass names with descriptions
- Suggests `measure_all()` if circuit has no measurement detected

```typescript
// src/completion.ts
import * as vscode from 'vscode';

export class QuFlowCompletionProvider implements vscode.CompletionItemProvider {
    provideCompletionItems(doc: vscode.TextDocument, pos: vscode.Position) {
        const line = doc.lineAt(pos).text;
        const items: vscode.CompletionItem[] = [];

        if (line.includes('PassManager([')) {
            const passes = [
                'CancelAdjacentInverses', 'MergeRotations',
                'VF2PlacementPass', 'SABRERouterV2', 'UnrollToNativeGateSet'
            ];
            for (const p of passes) {
                const item = new vscode.CompletionItem(`"${p}"`,
                    vscode.CompletionItemKind.EnumMember);
                item.detail = `QuFlow PassManager pass: ${p}`;
                items.push(item);
            }
        }
        return items;
    }
}
```

---

# C. zuntenium-workspace — Workspace UI Extension

## TreeView for Circuits and Jobs

```typescript
// src/circuitTree.ts
import * as vscode from 'vscode';
import * as path from 'path';

export class CircuitTreeProvider implements vscode.TreeDataProvider<CircuitItem> {
    getTreeItem(element: CircuitItem): vscode.TreeItem { return element; }

    getChildren(element?: CircuitItem): CircuitItem[] {
        if (!element) {
            return [
                new CircuitItem('Local Circuits', vscode.TreeItemCollapsibleState.Expanded),
                new CircuitItem('Recent Jobs',    vscode.TreeItemCollapsibleState.Collapsed),
                new CircuitItem('Backends',       vscode.TreeItemCollapsibleState.Collapsed),
            ];
        }
        return [];
    }
}

class CircuitItem extends vscode.TreeItem {
    constructor(label: string, state: vscode.TreeItemCollapsibleState) {
        super(label, state);
        this.iconPath = new vscode.ThemeIcon('circuit-board');
    }
}
```

---

# D. zuntenium-api-explorer — API Explorer Extension

## WebView Panel for Live API Testing

```typescript
// src/apiExplorer.ts
import * as vscode from 'vscode';

export function openAPIExplorer(context: vscode.ExtensionContext) {
    const panel = vscode.window.createWebviewPanel(
        'zunteniumAPI', 'QuFlow API Explorer',
        vscode.ViewColumn.Two,
        { enableScripts: true }
    );

    panel.webview.html = `<!DOCTYPE html>
<html><body>
<h2>QuFlow API Explorer</h2>
<select id="endpoint">
    <option value="/circuit/bell">POST /circuit/bell</option>
    <option value="/circuit/vqe-energy">POST /circuit/vqe-energy</option>
    <option value="/health">GET /health</option>
</select>
<textarea id="body" rows="5">{"n_qubits": 2, "shots": 1024}</textarea>
<button onclick="send()">Run</button>
<pre id="result"></pre>
<script>
async function send() {
    const ep = document.getElementById('endpoint').value;
    const body = document.getElementById('body').value;
    const r = await fetch('http://localhost:8000' + ep,
        {method: ep.startsWith('GET') ? 'GET' : 'POST',
         headers: {'Content-Type':'application/json'}, body});
    document.getElementById('result').textContent = JSON.stringify(await r.json(), null, 2);
}
</script>
</body></html>`;
}
```
