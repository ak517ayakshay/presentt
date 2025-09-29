# 🔍 Automated Data Flow Debugging Tool - Process Flow

## Overview
This flowchart explains the comprehensive debugging process for identifying why member data flow has stopped.

---

## 🚀 **STEP 1: Data Processing Check**

```
Member Data Flow Analysis
├── Is member data processing within 24h?
│   ├── ✅ YES → Data flowing normally
│   └── ❌ NO → Check global processing
│       ├── Is ANY member processing globally?
│       │   ├── ✅ YES → Member-specific issue
│       │   └── ❌ NO → Global processing system down
│       │       └── Show: Last global processing time
│       └── Show member metrics:
│           ├── Last processed time
│           ├── P95 ingest lag
│           ├── Max ingest lag
│           └── Total processed events
```

---

## 🌐 **STEP 2: Webhook Flow Check**

```
TryTerra Webhook Analysis
├── Are webhooks coming for this member within 24h?
│   ├── ✅ YES → Webhooks flowing
│   └── ❌ NO → Check global webhook status
│       ├── Are webhooks coming globally?
│       │   ├── ✅ YES → Member-specific webhook issue
│       │   └── ❌ NO → Global webhook system down
│       │       └── Show: Last global webhook time
│       └── Show webhook metrics:
│           ├── Last webhook time
│           ├── Webhook count (24h/7d)
│           └── Provider breakdown
```

---

## 🔐 **STEP 3: TryTerra Authentication Check**

```
Authentication Status Analysis
├── Is TryTerra auth valid?
│   ├── ✅ YES → Auth is working
│   └── ❌ NO → Authentication expired
│       └── Show:
│           ├── Expired providers list
│           ├── Connected devices
│           └── Last auth update
```

---

## 📱 **STEP 4: App Usage Check**

```
App Activity Analysis
├── Is app active (keep_alive events in 7d)?
│   ├── ✅ YES → App is active
│   └── ❌ NO → Check recent activity
│       ├── Last keep_alive event
│       ├── Activity count (24h/7d)
│       └── App status (active/inactive/deleted)
```

---

## 💓 **STEP 5: Native Vitals Analysis**

```
Native Vitals Check
├── Are native vitals present?
│   ├── ✅ YES → User active in app
│   │   ├── Count (24h): X vitals
│   │   ├── Count (7d): Y vitals
│   │   └── Latest vital time
│   └── ❌ NO → No app activity
```

---

## 🎯 **ROOT CAUSE DETERMINATION**

### **Priority 1: Authentication Issues**
```
TryTerra Auth Expired
├── Root Cause: "TryTerra authentication expired"
├── Action: "Re-authenticate TryTerra connection"
├── Severity: HIGH
└── Resolution: 5-10 minutes
```

### **Priority 2: Data Flow Issues**

#### **2A: Global System Issues**
```
Global Processing Down
├── Root Cause: "Global data processing system issue"
├── Action: "Check data processing pipeline"
├── Severity: CRITICAL
└── Resolution: 30-60 minutes

Global Webhook Down
├── Root Cause: "Global webhook system issue"
├── Action: "Check TryTerra webhook delivery"
├── Severity: CRITICAL
└── Resolution: 30-60 minutes
```

#### **2B: Member-Specific Issues**

##### **User Not Wearing Device**
```
Condition: (Native vitals exist) AND (No TryTerra data)
├── Root Cause: "User not wearing device"
├── Action: "Contact user to check device usage"
├── Severity: MEDIUM
├── Details: "User active in app (X native vitals in 7d, Y in 24h) but no device data from TryTerra"
└── Resolution: User action required
```

##### **No Device Activity**
```
Condition: (No native vitals) AND (No TryTerra webhooks)
├── Root Cause: "No device activity"
├── Action: "Contact user to check device connection"
├── Severity: HIGH
├── Details: "No native vitals or TryTerra webhooks for this member"
└── Resolution: User action required
```

##### **Data Processing Issue**
```
Condition: (Webhooks flowing) AND (No processing)
├── Root Cause: "Member-specific data processing issue"
├── Action: "Check member-specific processing pipeline"
├── Severity: HIGH
├── Details: "Webhooks flowing for this member but no processing"
└── Resolution: Technical team required
```

### **Priority 3: App Usage Issues**

#### **App Deleted**
```
Condition: No keep_alive events in 7 days
├── Root Cause: "User deleted the app"
├── Action: "Contact user to reinstall app"
├── Severity: CRITICAL
└── Resolution: User action required
```

#### **App Inactive**
```
Condition: App exists but no recent activity
├── Root Cause: "App is inactive"
├── Action: "Contact user to check app usage"
├── Severity: MEDIUM
└── Resolution: User action required
```

---

## 📊 **OUTPUT STRUCTURE**

### **Member Debug Report**
```
├── Basic Info
│   ├── Member ID & Name
│   ├── Provider ID & Name
│   └── Debug Timestamp
├── Status
│   ├── Overall Status (data_flowing/data_stopped/error)
│   └── Debug Duration
├── Flow Metrics
│   ├── Processed Events Count
│   ├── Latest Processed Time
│   ├── Latest Webhook Time
│   ├── P95/Max Ingest Lag
│   └── Flow Status (24h/7d)
├── Authentication Status
│   ├── TryTerra Auth Status
│   ├── Expired Providers
│   └── Connected Devices
├── App Usage Metrics
│   ├── App Status (active/inactive/deleted)
│   ├── Activity Counts
│   └── Last Activity Time
├── Native Vitals Metrics
│   ├── Has Vitals (24h/7d)
│   ├── Vital Counts
│   └── Latest Vital Time
├── System Status
│   ├── Global Processing Status
│   ├── Global Webhook Status
│   └── System Health
├── Root Cause Analysis
│   ├── Root Cause
│   ├── Recommended Action
│   ├── Severity Level
│   ├── Details
│   └── Estimated Resolution Time
└── Grafana Dashboard Link
```

---

## 🔄 **EXECUTION FLOW**

```
Start Debugging
├── Run all analyses concurrently (async)
│   ├── Data Flow Analysis
│   ├── Authentication Check
│   ├── App Usage Check
│   ├── Native Vitals Check
│   └── Global System Check
├── Determine overall status
│   ├── Data flowing → Success
│   └── Data stopped → Root cause analysis
├── Generate comprehensive report
└── Return structured Pydantic model
```

---

## 🎯 **KEY DECISION POINTS**

1. **Is data processing?** → Check global vs member-specific
2. **Are webhooks coming?** → Check global vs member-specific  
3. **Is auth valid?** → Check expired providers
4. **Is app active?** → Check keep_alive events
5. **Are native vitals present?** → Determine device usage
6. **Combine all factors** → Determine root cause

---

## 📈 **PERFORMANCE METRICS**

- **Concurrent Execution**: All checks run in parallel
- **Average Debug Time**: ~2-3 seconds per member
- **Batch Processing**: Multiple members processed simultaneously
- **Memory Efficient**: Streaming data processing
- **Error Handling**: Graceful failure with detailed error messages

---

## 🎨 **VISUALIZATION OUTPUTS**

- **Grafana Dashboards**: Direct links to member-specific views
- **Structured Tables**: Clean, sortable data presentation
- **JSON Export**: Machine-readable format for APIs
- **Pydantic Models**: Type-safe, validated data structures
- **Summary Statistics**: Provider-level aggregations

---

*This flowchart represents the complete automated debugging process for identifying and resolving data flow issues in the Alyf health monitoring system.*
