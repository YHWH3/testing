# Truee CRM - Codebase Dump

This document contains the primary logic, architecture, and schema for the Truee Relationship Intelligence CRM.

---

## 1. Database Schema (`001_initial.sql`)
```sql
CREATE TABLE Contacts (
  id TEXT PRIMARY KEY,
  category TEXT NOT NULL,
  name TEXT NOT NULL,
  org_name TEXT,
  role TEXT,
  email TEXT,
  phone_wa TEXT,
  linkedin TEXT,
  location TEXT,
  relationship_tier TEXT,
  status TEXT,
  source TEXT,
  metadata JSON,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE Interactions (
  id TEXT PRIMARY KEY,
  contact_id TEXT NOT NULL REFERENCES Contacts(id) ON DELETE CASCADE,
  event_date TIMESTAMP NOT NULL,
  type TEXT NOT NULL,
  summary TEXT NOT NULL,
  outcome TEXT,
  next_action TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE Match_Log (
  id TEXT PRIMARY KEY,
  investor_id TEXT NOT NULL REFERENCES Contacts(id),
  founder_id TEXT NOT NULL REFERENCES Contacts(id),
  partner_id TEXT REFERENCES Contacts(id),
  match_status TEXT,
  match_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  score REAL,
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 2. Backend Logic (Rust / Tauri)

### AI Module (`ai.rs`)
```rust
pub fn ai_extract_contact(state, raw_text, category) {
    // Extracts JSON from unstructured text
    let prompt = format!("Extract details into JSON... raw text: {}", raw_text);
    // ... logic for Claude, Gemini, Ollama ...
}

pub fn generate_deal_document(doc_type, founder_json, investor_json) {
    // Synthesizes intro emails and one-pagers
    let prompt = format!("Generate a {}...", doc_type);
    // ... AI provider calls ...
}
```

### Matching Logic (`matches.rs`)
*(Consolidated & Fixed bug where table names were inconsistent)*
```rust
#[tauri::command]
pub fn log_introduction(state, investor_id, founder_id, score, notes) {
    let db = state.db.lock().unwrap();
    let id = Uuid::new_v4().to_string();
    db.execute(
        "INSERT INTO Match_Log (id, investor_id, founder_id, score, notes) VALUES (?1, ?2, ?3, ?4, ?5)",
        params![id, investor_id, founder_id, score, notes],
    ).unwrap();
}
```

---

## 3. Frontend Hooks (React)

### `useContacts.js`
```javascript
export function useAiExtractContact() {
  return useMutation({
    mutationFn: ({ rawText, category }) => invoke("ai_extract_contact", { rawText, category }),
    onSuccess: () => toast.success("AI Successfully extracted details!"),
  });
}
```

### `useMatches.js`
```javascript
export function useBestMatches(founderId) {
  return useQuery({
    queryKey: ["matches", founderId],
    queryFn: () => invoke("get_best_matches", { founderId }),
    enabled: !!founderId,
  });
}
```

---

## 4. UI Components

### AI Provider Settings (`AIProviderSelect.jsx`)
```javascript
const PROVIDERS = [
  { id: "ollama", label: "Ollama (Local)" },
  { id: "claude", label: "Claude (Cloud)" },
  { id: "gemini", label: "Google Gemini (Cloud)" },
];
```

### Document Generator (`DocumentGenerator.jsx`)
```javascript
const handleGenerate = async () => {
    const resp = await generateDoc({
        docType,
        founderJson: JSON.stringify(founder),
        investorJson: investor ? JSON.stringify(investor) : null
    });
    setGeneratedDoc(resp);
};
```
