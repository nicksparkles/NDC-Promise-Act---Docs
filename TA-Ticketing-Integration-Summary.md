# TA Ticketing Process Integration Summary

## Quick Reference for Status Change Triggers

This document provides a focused summary for the TA ticketing process integration, highlighting the key fields and triggers available for automated workflow management.

## Integration Flow Context

**Important**: The HubSpot-WizeHive integration is **user-initiated**, not webhook-triggered. The flow is:

1. **HubSpot Form** → Contact/Company created
2. **HubSpot Workflow** → Eligibility check → Email sent with personalized link
3. **User Clicks** `https://mnpromise.sprkl.to/?contactId={id}` → **Integration activates**
4. **System creates** WizeHive User/Profile/Application → **Updates HubSpot** with WizeHive IDs
5. **Ongoing sync** of application status changes from WizeHive → HubSpot

## Primary Status Change Triggers

### 1. **Application Folder Status** (`wizehivefoldername`)
- **Purpose**: Primary status indicator tracking application progression
- **Usage**: Workflow trigger for status-based automation
- **Values**: Folder names in WizeHive represent application stages
- **Update Frequency**: Real-time when application moves between stages

### 2. **Folder Modified Timestamp** (`wizehive_folder_modified_at`)
- **Purpose**: Change detection for automation triggers
- **Usage**: Detect when any status change occurs
- **Format**: ISO timestamp
- **Reliability**: High - updates with any folder/status change

### 3. **Approval Status** (`wizehive_approved_amount`)
- **Purpose**: Financial decision indicator
- **Usage**: Trigger approval/rejection workflows
- **Logic**: 
  - `null` or `0` = Pending/Rejected
  - `> 0` = Approved with amount
- **Comparison**: Compare with `wizehive_request_amount`

### 4. **Feedback/Notes** (`wizehive_feedback`)
- **Purpose**: Status change details and requirements
- **Usage**: Contextual information for automated responses
- **Content**: Status change notes, requirements, next steps
- **Trigger Potential**: Text analysis for specific keywords/phrases

## Recommended Workflow Configuration

### For Automated TA Ticket Creation:

#### Primary Trigger Fields:
1. **`wizehivefoldername`** - Monitor for specific folder names indicating need for TA support
2. **`wizehive_folder_modified_at`** - Timestamp-based change detection
3. **`wizehive_approved_amount`** - Financial status changes

#### Secondary Context Fields:
- **`wizehive_record_id`** - Unique application identifier for ticket linking
- **`wizehive_request_amount`** - Original request for context
- **`wizehive_feedback`** - Detailed status information
- **`wizehiveuserid`** - User account linkage

### Example Workflow Logic:

**Trigger Conditions for TA Ticket Creation:**

1. **Status Change Detection**: Monitor `wizehive_folder_modified_at` for changes
2. **Status Review**: Check `wizehivefoldername` for specific values indicating TA need:
   - "Review Required"
   - "Additional Documentation" 
   - "Clarification Needed"
   - "Technical Assistance Requested"
3. **Ticket Creation**: When conditions met, create TA ticket with context:
   - Application ID from `wizehive_record_id`
   - Current status from `wizehivefoldername`
   - Last update time from `wizehive_folder_modified_at`
   - Financial context from `wizehive_request_amount` and `wizehive_approved_amount`
   - Status details from `wizehive_feedback`
   - Contact information from HubSpot contact record

## Available Data for TA Tickets

### Application Context:
- **Business Name**: `contact.associatedCompany.name`
- **Applicant Name**: `contact.firstname + contact.lastname`
- **Email**: `contact.email`
- **Phone**: `contact.phone`
- **Application Date**: Available through WizeHive sync

### Financial Information:
- **Requested Amount**: `wizehive_request_amount`
- **Approved Amount**: `wizehive_approved_amount`
- **Decision Status**: Compare requested vs approved

### Status Information:
- **Current Stage**: `wizehivefoldername`
- **Last Update**: `wizehive_folder_modified_at`
- **Status Notes**: `wizehive_feedback`
- **Application ID**: `wizehive_record_id`

### Business Details:
- **Business Structure**: Available in company properties
- **Physical Location**: Available in company properties
- **Business Description**: Available in company properties

## Sync Frequency & Reliability

### Current Implementation:
- **Sync Method**: Scheduled or manual trigger
- **Frequency**: Recommended every 15-30 minutes during business hours
- **Reliability**: High with health checks and error recovery
- **Data Freshness**: Timestamp fields show last update time

### Recommended for TA Integration:
- **Regular Monitoring**: Check for status changes every 15-30 minutes
- **Real-time Alerts**: Set up notifications when sync fails or data becomes stale
- **Business Hours Focus**: More frequent monitoring during peak application periods

## Error Handling & Edge Cases

### Common Scenarios:
1. **Missing Applications**: Some contacts may not have WizeHive applications yet
2. **Incomplete Data**: New applications may have partial information
3. **Sync Failures**: Network issues or API limits
4. **Data Lag**: Time between WizeHive changes and HubSpot updates

### Mitigation Strategies:
- Check for existence of `wizehive_record_id` before processing
- Validate timestamp freshness before triggering workflows
- Implement retry logic for failed sync operations
- Use fallback fields when primary data is unavailable

## Integration Testing Recommendations

### Test Scenarios:
1. **Status Change Detection**: Verify triggers fire on folder movements
2. **Amount Changes**: Test approval/rejection workflows
3. **Feedback Updates**: Ensure contextual information flows correctly
4. **Edge Cases**: Test with missing or incomplete data
5. **Performance**: Monitor workflow execution time and reliability

### Validation Points:
- **Field Population**: Confirm all trigger fields contain expected data
- **Timestamp Accuracy**: Verify change detection timing works correctly
- **Status Logic**: Test workflow behavior with various folder status combinations
- **Context Data**: Validate ticket creation includes complete application information

---

**Quick Start Checklist for TA Integration:**

- [ ] Set up monitoring to check for data changes every 15-30 minutes
- [ ] Configure workflow triggers on `wizehivefoldername` and `wizehive_folder_modified_at`
- [ ] Define specific folder names that require TA intervention
- [ ] Include context fields in ticket creation (amounts, feedback, contact info)
- [ ] Set up alerts for data sync failures and stale information
- [ ] Test workflow with various application status scenarios
- [ ] Document folder name patterns that trigger TA tickets
- [ ] Verify user engagement detection (wizehive_record_id exists)

**Contact for Business Process Questions:**  
Integration team - refer to main documentation for detailed field specifications and mapping logic
