# HubSpot ↔ WizeHive Data Flow Diagram

## Visual Data Flow Architecture

```mermaid
graph TB
    %% Pre-Integration Flow
    subgraph PreFlow["📝 Pre-Integration Process"]
        FORM[HubSpot Form<br/>Submission]
        WF_HS[HubSpot Workflow<br/>Eligibility Check]
        EMAIL[Email Generated<br/>with MN Promise Link]
        USER[User Receives<br/>Email]
    end

    %% User Entry Point
    subgraph UserEntry["👤 User Interaction"]
        CLICK[User Clicks Link<br/>mnpromise.sprkl.to/?contactId=X]
        LAND[MN Promise<br/>Landing Page]
    end

    %% HubSpot Components
    subgraph HubSpot["🔵 HubSpot CRM"]
        HC[Contact Record]
        HCO[Company Record]
        HU[Property Updates]
    end

    %% Integration Layer
    subgraph Integration["⚙️ Integration Service (Node.js)"]
        API[API Endpoints]
        WM[WizeHive Mapper]
        HS[HubSpot Service]
        WS[WizeHive Service]
        DB[(PostgreSQL<br/>Token Storage)]
    end

    %% WizeHive Components
    subgraph WizeHive["🟢 WizeHive"]
        WU[User Record<br/>Form: 330365]
        WP[Profile Record<br/>Form: 330376]
        WA[Application Record<br/>Form: 330374]
        WF[Folder/Status]
    end

    %% Pre-Flow
    FORM --> WF_HS
    WF_HS -->|If Eligible| EMAIL
    EMAIL --> USER
    USER --> CLICK

    %% Primary Flow: User-Initiated HubSpot → WizeHive
    CLICK --> LAND
    LAND -->|contactId from URL| API
    API --> HS
    HS -->|Fetch Contact + Company| HC
    HS -->|Fetch Contact + Company| HCO
    API --> WM
    WM -->|Map Properties| WS
    WS -->|1. Find/Create User| WU
    WS -->|2. Create Profile| WP
    WS -->|3. Create Application<br/>(if enabled)| WA
    WS -->|Update HubSpot IDs| HU
    WA -->|Redirect User<br/>to WizeHive Portal| WF
    DB -->|OAuth Tokens| WS

    %% Reverse Flow: WizeHive → HubSpot
    WF -->|Status Changes| WA
    WA -->|Scheduled Sync| API
    API -->|POST /wizehive/jobs/sync_folders_to_hubspot| WS
    WS -->|Fetch Applications| WA
    WS -->|Fetch Profiles| WP
    WS -->|Fetch Users| WU
    WS -->|Sync Status Data| HS
    HS -->|Update Properties| HU

    %% Styling
    classDef preflow fill:#f8f9fa,stroke:#6c757d,stroke-width:2px
    classDef userentry fill:#fff3cd,stroke:#856404,stroke-width:2px
    classDef hubspot fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef wizehive fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef integration fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    
    class FORM,WF_HS,EMAIL,USER preflow
    class CLICK,LAND userentry
    class HC,HCO,HU hubspot
    class WU,WP,WA,WF wizehive
    class API,WM,HS,WS,DB integration
```

## Detailed Data Mapping Flow

```mermaid
graph LR
    %% HubSpot Contact Properties
    subgraph HSContact["HubSpot Contact"]
        HSC1[firstname]
        HSC2[lastname]
        HSC3[email]
        HSC4[phone]
        HSC5[mobile_number]
        HSC6[address]
        HSC7[city]
        HSC8[state]
        HSC9[zip_code]
        HSC10[r2_date_of_birth]
        HSC11[applying_themselves_or_helping_someone]
    end

    %% HubSpot Company Properties
    subgraph HSCompany["HubSpot Company"]
        HSO1[name]
        HSO2[business_structure]
        HSO3[address]
        HSO4[city]
        HSO5[state]
        HSO6[zip]
        HSO7[phone]
        HSO8[website]
        HSO9[business_description]
        HSO10[what_type_of_physical_space...]
    end

    %% Mapping Layer
    subgraph Mapper["🔄 Mapping Service"]
        MAP[WizeHiveMapperService]
        BSM[Business Structure<br/>Mapping]
    end

    %% WizeHive Profile Fields
    subgraph WizeHiveProfile["WizeHive Profile (Form: 330376)"]
        WHP1[field6132686 - First Name]
        WHP2[field6132685 - Last Name]
        WHP3[field6132684 - Email]
        WHP4[field6182234 - Phone]
        WHP5[field6132683 - Mobile Phone]
        WHP6[field6332295 - Home Street]
        WHP7[field6332297 - Home City]
        WHP8[field6425785 - Home State]
        WHP9[field6332298 - Home ZIP]
        WHP10[field6332290 - Date of Birth]
        WHP11[field6182182 - Who Is Completing]
        WHP12[field6132666 - Organization Name]
        WHP13[field6132687 - Business Structure]
        WHP14[field6132682 - Business Street]
        WHP15[field6132681 - Business City]
        WHP16[field6425786 - Business State]
        WHP17[field6132680 - Business ZIP]
        WHP18[field6370064 - Physical Operating Location]
    end

    %% Contact Mappings
    HSC1 --> MAP
    HSC2 --> MAP
    HSC3 --> MAP
    HSC4 --> MAP
    HSC5 --> MAP
    HSC6 --> MAP
    HSC7 --> MAP
    HSC8 --> MAP
    HSC9 --> MAP
    HSC10 --> MAP
    HSC11 --> MAP

    %% Company Mappings
    HSO1 --> MAP
    HSO2 --> BSM
    HSO3 --> MAP
    HSO4 --> MAP
    HSO5 --> MAP
    HSO6 --> MAP
    HSO7 --> MAP
    HSO8 --> MAP
    HSO9 --> MAP
    HSO10 --> MAP

    %% Mapping to WizeHive
    MAP --> WHP1
    MAP --> WHP2
    MAP --> WHP3
    MAP --> WHP4
    MAP --> WHP5
    MAP --> WHP6
    MAP --> WHP7
    MAP --> WHP8
    MAP --> WHP9
    MAP --> WHP10
    MAP --> WHP11
    MAP --> WHP12
    MAP --> WHP14
    MAP --> WHP15
    MAP --> WHP16
    MAP --> WHP17
    MAP --> WHP18
    
    BSM --> WHP13

    %% Styling
    classDef hubspot fill:#e1f5fe,stroke:#01579b,stroke-width:1px
    classDef wizehive fill:#e8f5e8,stroke:#2e7d32,stroke-width:1px
    classDef mapper fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    
    class HSC1,HSC2,HSC3,HSC4,HSC5,HSC6,HSC7,HSC8,HSC9,HSC10,HSC11,HSO1,HSO2,HSO3,HSO4,HSO5,HSO6,HSO7,HSO8,HSO9,HSO10 hubspot
    class WHP1,WHP2,WHP3,WHP4,WHP5,WHP6,WHP7,WHP8,WHP9,WHP10,WHP11,WHP12,WHP13,WHP14,WHP15,WHP16,WHP17,WHP18 wizehive
    class MAP,BSM mapper
```

## Status Change Trigger Flow

```mermaid
graph TD
    %% WizeHive Status Changes
    subgraph WizeHive["🟢 WizeHive Application Management"]
        WF1[Application Created]
        WF2[Status Changed<br/>Folder Movement]
        WF3[Review Completed]
        WF4[Approval/Rejection]
        WF5[Amount Modified]
        WF6[Feedback Added]
    end

    %% Sync Process
    subgraph Sync["🔄 Sync Process"]
        ST[Sync Trigger<br/>Manual/Scheduled]
        SF[Sync Function<br/>syncAllApplicationFoldersToHubSpot()]
        FA[Fetch All Applications]
        FP[Fetch Profiles]
        FU[Fetch Users]
        LH[Lookup HubSpot Contacts]
    end

    %% HubSpot Updates
    subgraph HubSpot["🔵 HubSpot CRM Updates"]
        HP1[wizehivefoldername]
        HP2[wizehive_folder_modified_at]
        HP3[wizehive_approved_amount]
        HP4[wizehive_request_amount]
        HP5[wizehive_feedback]
        HP6[wizehive_record_id]
    end

    %% TA Ticketing Process
    subgraph TA["🎫 TA Ticketing Process"]
        TT1[Status Change Detection]
        TT2[Workflow Trigger]
        TT3[Ticket Creation/Update]
        TT4[Notification]
        TT5[Case Management]
    end

    %% Flow
    WF1 --> WF2
    WF2 --> WF3
    WF3 --> WF4
    WF4 --> WF5
    WF5 --> WF6
    
    WF2 --> ST
    WF4 --> ST
    WF5 --> ST
    WF6 --> ST
    
    ST --> SF
    SF --> FA
    FA --> FP
    FP --> FU
    FU --> LH
    
    LH --> HP1
    LH --> HP2
    LH --> HP3
    LH --> HP4
    LH --> HP5
    LH --> HP6
    
    HP1 --> TT1
    HP2 --> TT1
    HP3 --> TT1
    HP5 --> TT1
    
    TT1 --> TT2
    TT2 --> TT3
    TT3 --> TT4
    TT4 --> TT5

    %% Styling
    classDef wizehive fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef sync fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    classDef hubspot fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef ta fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    
    class WF1,WF2,WF3,WF4,WF5,WF6 wizehive
    class ST,SF,FA,FP,FU,LH sync
    class HP1,HP2,HP3,HP4,HP5,HP6 hubspot
    class TT1,TT2,TT3,TT4,TT5 ta
```

## Business Structure Mapping Logic

```mermaid
graph LR
    subgraph HSStructures["HubSpot Business Structures"]
        HS1[Sole Proprietor]
        HS2[Single Member LLC]
        HS3[Limited Liability Company filing as a corporation]
        HS4[Business Corporation]
        HS5[Cooperative]
        HS6[Limited Liability Partnership]
        HS7[Limited Partnership]
        HS8[Nonprofit Corporation]
    end

    subgraph Mapping["🔄 Structure Mapping"]
        MAP[BUSINESS_STRUCTURE_MAP]
    end

    subgraph WizeHiveStructures["WizeHive Business Structures"]
        WH1[Sole proprietor 1040 Schedule C]
        WH2[Single Member Limited Liability Company]
        WH3[Limited Liability Company filing as a corporation]
        WH4[Business Corporation]
        WH5[Cooperative]
        WH6[Limited Liability Partnership]
        WH7[Limited Partnership]
        WH8[Nonprofit Corporation]
    end

    HS1 --> MAP
    HS2 --> MAP
    HS3 --> MAP
    HS4 --> MAP
    HS5 --> MAP
    HS6 --> MAP
    HS7 --> MAP
    HS8 --> MAP

    MAP --> WH1
    MAP --> WH2
    MAP --> WH3
    MAP --> WH4
    MAP --> WH5
    MAP --> WH6
    MAP --> WH7
    MAP --> WH8

    %% Styling
    classDef hubspot fill:#e1f5fe,stroke:#01579b,stroke-width:1px
    classDef wizehive fill:#e8f5e8,stroke:#2e7d32,stroke-width:1px
    classDef mapper fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    
    class HS1,HS2,HS3,HS4,HS5,HS6,HS7,HS8 hubspot
    class WH1,WH2,WH3,WH4,WH5,WH6,WH7,WH8 wizehive
    class MAP mapper
```

---

**Note**: These diagrams show the complete data flow architecture between HubSpot and WizeHive systems. The status change triggers are particularly important for the TA ticketing process integration, allowing automated workflows based on application status changes.
