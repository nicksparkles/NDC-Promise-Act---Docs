# HubSpot-WizeHive Integration Documentation

## NDC Identity Verification Project

This repository contains comprehensive technical documentation for the HubSpot-WizeHive data integration system used in the NDC Identity Verification project for the MN Promise Act program.

---

## 📋 **Documentation Overview**

### **Core Technical Documentation**
- **[Main Integration Documentation](./HubSpot-WizeHive-Data-Flow-Documentation.md)** - Complete technical specifications, property mappings, and system architecture
- **[Visual Data Flow Diagrams](./HubSpot-WizeHive-Data-Flow-Diagram.md)** - Mermaid diagrams showing system flows and data mappings

### **Operational Guides**
- **[TA Ticketing Integration Summary](./TA-Ticketing-Integration-Summary.md)** - Quick reference for status change triggers and workflow automation
- **[Self-Administration & Troubleshooting Guide](./Self-Administration-Troubleshooting-Guide.md)** - Step-by-step troubleshooting for common issues

---

## 🏗️ **System Architecture**

The integration connects HubSpot CRM with WizeHive application management through a user-initiated flow:

```
HubSpot Form → HubSpot Workflow → Email Generation → User Clicks Link
                                                          ↓
MN Promise Website → Integration Service → WizeHive Creation → HubSpot Update
                                                          ↓
                            Status Changes ← WizeHive Applications
                                                          ↓
                            HubSpot Sync ← Integration Service
                                                          ↓
                                              TA Ticketing Triggers
```

---

## ⚠️ **Critical Design Constraints**

### **Single Entry Point Policy**
The integration uses a **user-initiated, email-link approach** by design. This is the **ONLY authorized method** for creating WizeHive records because:

- **WizeHive Platform Limitations**: Significant API and workflow constraints
- **Platform End-of-Life**: WizeHive is deprecated, being replaced by Submittable
- **Migration Timeline**: No time available to migrate to new platform for this project
- **Data Integrity**: Single controlled entry point prevents sync conflicts
- **Custom Orchestration**: Landing page handles complex data mapping at one controlled point

**Alternative integration methods should not be implemented.**

---

## 🚀 **Quick Start Guide**

### **For TA Ticketing Integration:**
1. Review **[TA Ticketing Integration Summary](./TA-Ticketing-Integration-Summary.md)**
2. Set up monitoring on these key fields:
   - `wizehivefoldername` - Primary status indicator
   - `wizehive_folder_modified_at` - Change detection
   - `wizehive_approved_amount` - Financial decisions
   - `wizehive_feedback` - Status details

### **For Troubleshooting:**
1. Check **[Self-Administration Guide](./Self-Administration-Troubleshooting-Guide.md)**
2. Common fix: Clear HubSpot "Wizehive User ID" if WizeHive user doesn't exist
3. User retries MN Promise email link

### **For Technical Implementation:**
1. Start with **[Main Documentation](./HubSpot-WizeHive-Data-Flow-Documentation.md)**
2. Review **[Visual Diagrams](./HubSpot-WizeHive-Data-Flow-Diagram.md)** for system understanding
3. Reference **[Property Mappings](./HubSpot-WizeHive-Data-Flow-Documentation.md#detailed-property-mappings)** for field relationships

---

## 📊 **Key Data Mappings**

### **Contact-Level Properties**
| HubSpot Property | WizeHive Field ID | Purpose |
|------------------|-------------------|---------|
| `firstname` | `field6132686` | Primary applicant name |
| `lastname` | `field6132685` | Primary applicant name |
| `email` | `field6132684` | Primary applicant contact |
| `phone` | `field6182234` | Primary applicant contact |

### **Company-Level Properties**
| HubSpot Property | WizeHive Field ID | Purpose |
|------------------|-------------------|---------|
| `name` | `field6132666` | Business name |
| `business_structure` | `field6132687` | Business type (mapped values) |
| `address` | `field6132682` | Business address |

### **Status Tracking Fields**
| HubSpot Property | Purpose | TA Ticketing Use |
|------------------|---------|------------------|
| `wizehivefoldername` | Application status | Primary trigger field |
| `wizehive_folder_modified_at` | Change timestamp | Change detection |
| `wizehive_approved_amount` | Financial decision | Approval workflows |
| `wizehive_feedback` | Status details | Context information |

---

## 🔄 **Integration Behavior**

### **Data Creation Flow**
- **User Action**: Clicking email link creates WizeHive user, profile, and optionally application
- **Status Monitoring**: System continuously monitors WizeHive application folder changes
- **HubSpot Updates**: Status changes in WizeHive automatically sync back to HubSpot
- **Timing**: Data appears in HubSpot only after user engages with email link

### **Sync Frequency & Reliability**
- **Real-time**: User-initiated creation happens immediately when link is clicked
- **Status Updates**: WizeHive folder changes sync to HubSpot on scheduled basis
- **Data Freshness**: Status change timestamps indicate when last sync occurred

---

## 🛡️ **Data Integrity & Control**

- **Single Entry Point**: Only email link creates WizeHive records - no other methods allowed
- **User Consent**: Integration only activates when user clicks link (opt-in approach)
- **Data Consistency**: All field mappings follow standardized business rules
- **Change Tracking**: System maintains timestamps and audit trail of status changes
- **Platform Constraints**: Integration designed around WizeHive limitations and deprecation timeline

---

## 📞 **Support & Escalation**

### **Self-Service Issues:**
- Individual user password reset failures
- Orphaned HubSpot references
- Test data cleanup
- Single contact integration retry

### **Escalate to Development:**
- Multiple users experiencing same issue
- Integration completely stops working
- Data sync between systems fails consistently
- System-wide connectivity or authentication issues

---

## 📝 **Documentation Updates**

**Last Updated**: September 19, 2025  
**Version**: 1.0  
**Project**: NDC Identity Verification  
**Integration**: HubSpot ↔ WizeHive  

For questions or updates to this documentation, contact the technical documentation team.

---

## 📄 **File Index**

1. **[HubSpot-WizeHive-Data-Flow-Documentation.md](./HubSpot-WizeHive-Data-Flow-Documentation.md)** - Complete technical specification
2. **[HubSpot-WizeHive-Data-Flow-Diagram.md](./HubSpot-WizeHive-Data-Flow-Diagram.md)** - Visual system diagrams
3. **[TA-Ticketing-Integration-Summary.md](./TA-Ticketing-Integration-Summary.md)** - Quick reference for workflows
4. **[Self-Administration-Troubleshooting-Guide.md](./Self-Administration-Troubleshooting-Guide.md)** - Operational troubleshooting guide
