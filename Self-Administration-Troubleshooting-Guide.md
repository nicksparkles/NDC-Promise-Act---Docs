# Self-Administration & Troubleshooting Guide

## HubSpot-WizeHive Integration Support

This guide provides step-by-step instructions for resolving common integration issues and performing self-administration tasks without requiring developer intervention.

---

## ⚠️ **IMPORTANT: Single Entry Point Policy**

**The MN Promise email link is the ONLY authorized way to create WizeHive records.** This restriction exists because:

- **WizeHive Limitations**: Significant API and workflow constraints in the platform
- **Platform Deprecation**: WizeHive is end-of-life, being replaced by Submittable
- **No Migration Time**: Project timeline doesn't allow migration to new platform
- **Data Integrity**: Single entry point prevents sync conflicts and data inconsistencies
- **Controlled Orchestration**: Custom landing page handles complex data mapping at one point

**Never attempt to create WizeHive records through alternative methods** - always use the email link workflow.

---

## 🚨 **Common Issue: Password Reset Email Fails**

### **Symptoms:**
- User receives eligible email and clicks MN Promise link
- User attempts password reset but gets error: *"Error resetting password. Please make sure this email address is correct."*
- Email address is verified correct
- No WizeHive profile exists for the user

### **Root Cause:**
This typically happens when:
1. User was previously tested/created in the system
2. WizeHive user/profile was deleted manually
3. HubSpot still contains old WizeHive User ID reference
4. System thinks user exists in WizeHive but they don't

### **Example Case:**
- **Contact**: https://app-na2.hubspot.com/contacts/44782674/record/0-1/248735495915
- **Email**: piconany@gmail.com
- **Issue**: WizeHive User ID exists in HubSpot but no corresponding WizeHive user

---

## 🛠️ **Self-Correction Procedure**

### **Method 1: Quick Reset (Recommended)**

#### **Step 1: Clear HubSpot References**
1. Go to the affected contact record in HubSpot
   - Example: https://app-na2.hubspot.com/contacts/44782674/record/0-1/248735495915
2. In the left-hand properties panel, locate **"Wizehive User ID"**
3. **Delete the value** (clear the field completely)
   - ⚠️ **ONLY do this if the WizeHive user record doesn't exist or has been deleted**

#### **Step 2: Test the Integration**
1. User should now be able to click the MN Promise registration link again
2. System will treat them as a new user
3. Integration should work normally

### **Method 2: Complete Reset (For Persistent Issues)**

If Method 1 doesn't resolve the issue, perform a complete reset:

#### **Step 1: Clean WizeHive (if user exists)**
1. **Log into WizeHive admin panel**
2. **Search for user by email**
3. **Delete the user record**
   - ⚠️ This will delete all associated applications/profiles for that user

#### **Step 2: Clean HubSpot References**
1. **Go to contact record in HubSpot**
2. **Clear these fields:**
   - **Wizehive User ID** → Delete value
   - **Has Wizehive Password** → Set to "No"
   - **WizeHive Folder Name** → Clear if present
   - **WizeHive Record ID** → Clear if present

#### **Step 3: Test Integration**
1. **User clicks MN Promise link again**
2. **System creates fresh WizeHive records**
3. **HubSpot gets updated with new WizeHive IDs**

---

## 🔍 **Diagnostic Checklist**

### **Before Making Changes:**

#### **Check HubSpot Contact:**
- [ ] Wizehive User ID field value (should be numeric or empty)
- [ ] Has Wizehive Password field (should be Yes/No)
- [ ] Email address matches what user is entering
- [ ] Contact was created recently or has been tested before

#### **Check WizeHive:**
- [ ] Search for user by email in WizeHive admin
- [ ] Verify if user record actually exists
- [ ] Check if profile/application records exist
- [ ] Note any error messages during search

#### **Check Integration Logs:**
- [ ] Review server logs for any creation errors
- [ ] Look for 404 errors when fetching WizeHive users
- [ ] Check for authentication token issues

---

## ⚠️ **Safety Guidelines**

### **What's Safe to Delete:**

#### **In HubSpot:**
- ✅ **Wizehive User ID** - Safe to clear if WizeHive user doesn't exist
- ✅ **Has Wizehive Password** - Safe to reset to "No"
- ✅ **WizeHive folder-related fields** - Safe to clear for retry

#### **In WizeHive:**
- ✅ **User records** - Safe to delete (will remove all associated data)
- ✅ **Profile records** - Safe to delete individually
- ✅ **Application records** - Safe to delete individually

### **What to NEVER Delete:**

#### **In HubSpot:**
- ❌ **Contact record itself**
- ❌ **Company record**
- ❌ **Core contact properties** (firstname, lastname, email, phone, etc.)
- ❌ **Business/application data** unrelated to WizeHive integration

#### **In WizeHive:**
- ❌ **Other users' records**
- ❌ **System configuration**
- ❌ **Active production applications** (unless specifically troubleshooting)

---

## 🚀 **Prevention Best Practices**

### **For Testing:**
1. **Use dedicated test emails** (e.g., test+1@domain.com, test+2@domain.com)
2. **Document test contacts** for easy cleanup
3. **Clean up test data** regularly
4. **Use staging environment** when available

### **For Production:**
1. **Verify email accuracy** before workflow execution
2. **Monitor integration logs** for failures
3. **Regular health checks** on sync processes
4. **User communication** about email accuracy importance

---

## 📋 **Quick Reference: Field Locations**

### **HubSpot Contact Properties:**
- **Wizehive User ID**: Left sidebar properties (custom property)
- **Has Wizehive Password**: Left sidebar properties (Yes/No dropdown)
- **WizeHive Folder Name**: Left sidebar properties (text field)
- **WizeHive Record ID**: Left sidebar properties (numeric field)

### **WizeHive Admin Locations:**
- **User Search**: Admin → Users → Search by email
- **Profile Management**: Admin → Profiles → Filter by user
- **Application Management**: Admin → Applications → Filter by profile

---

## 🆘 **When to Escalate**

### **Contact Development Team If:**
- Multiple users experiencing same issue simultaneously
- Integration completely stops working
- Authentication token issues persist
- HubSpot API returning errors
- WizeHive API returning errors
- Database connection problems

### **Self-Service Scenarios:**
- Individual user password reset failures
- Orphaned HubSpot references
- Test data cleanup
- Single contact integration retry
- Known duplicate user scenarios

---

## 📞 **Support Contacts**

### **For Technical Issues:**
- **Development Team**: [Contact information]
- **HubSpot Admin**: [Contact information]
- **WizeHive Admin**: [Contact information]

### **For Process Questions:**
- **TA Process Owner**: [Contact information]
- **Integration Team**: [Contact information]

---

## 📝 **Change Log Template**

When performing resets, document your actions:

```
Date: [DATE]
Contact: [HUBSPOT_CONTACT_URL]
Email: [USER_EMAIL]
Issue: [BRIEF_DESCRIPTION]
Actions Taken:
- [ ] Cleared HubSpot Wizehive User ID
- [ ] Set Has Wizehive Password to No
- [ ] Deleted WizeHive user record
- [ ] User retested integration
Result: [SUCCESS/FAILURE/NOTES]
```

---

**Quick Start Checklist for Password Reset Issues:**

- [ ] Verify user email accuracy
- [ ] Check if WizeHive user actually exists
- [ ] Clear HubSpot Wizehive User ID if no WizeHive user found
- [ ] Have user retry the MN Promise link
- [ ] Monitor for successful integration
- [ ] Document the resolution

This guide should handle 90% of integration issues that arise in day-to-day operations.
