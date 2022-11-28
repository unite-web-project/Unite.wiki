```mermaid
erDiagram

        StateCode {
            NE NE
AL AL
KY KY
OH OH
AK AK
LA LA
OK OK
AZ AZ
ME ME
OR OR
AR AR
MD MD
PA PA
MA MA
CA CA
MI MI
RI RI
CO CO
MN MN
SC SC
CT CT
MS MS
SD SD
DE DE
MO MO
TN TN
DC DC
MT MT
TX TX
FL FL
GA GA
NV NV
UT UT
NH NH
VT VT
HI HI
NJ NJ
VA VA
ID ID
NM NM
IL IL
NY NY
WA WA
IN IN
NC NC
WV WV
IA IA
ND ND
WI WI
KS KS
WY WY
        }
    


        Region {
            Great_Lakes Great_Lakes
Great_Plains Great_Plains
West_Southwest West_Southwest
East_Southwest East_Southwest
Central Central
        }
    


        Variant {
            Recognized_Service_Organization Recognized_Service_Organization
Elementary_School Elementary_School
Junior_High_School Junior_High_School
Senior_High_School Senior_High_School
K_12_School K_12_School
K_8_School K_8_School
Association_of_Schools Association_of_Schools
Church Church
        }
    


        Classroom {
            Departmentalized Departmentalized
Self_Contained Self_Contained
Self_Contained_Multi_Grade Self_Contained_Multi_Grade
        }
    


        Position {
            Deaconess Deaconess
Lutheran_Teacher Lutheran_Teacher
Director_of_Christian_Education Director_of_Christian_Education
Director_of_Parish_Music Director_of_Parish_Music
Director_of_Christian_Outreach Director_of_Christian_Outreach
Director_of_Church_Ministries Director_of_Church_Ministries
Director_of_Family_Life_Ministries Director_of_Family_Life_Ministries
        }
    


        SocialSecurityContribution {
            Employer_Pays_All Employer_Pays_All
Employer_Pays_Part Employer_Pays_Part
Worker_Pays_All Worker_Pays_All
        }
    


        HealthCoverage {
            Worker_and_Children Worker_and_Children
Family Family
Worker_Only Worker_Only
        }
    


        HealthPlan {
            Concordia_Plan Concordia_Plan
None None
Other Other
        }
    


        HousingAllowanceType {
            Salary Salary
Stipend Stipend
Provided Provided
        }
    


        PlacementRequestStatus {
            Pending Pending
Approved Approved
Denied Denied
Cancelled Cancelled
Fulfilled Fulfilled
        }
    


        CallStatus {
            Expressed Expressed
Declined Declined
Extended Extended
Accepted Accepted
        }
    
  Example {
    String id PK 
    DateTime createdAt  
    DateTime updatedAt  
    }
  

  Account {
    String id PK 
    String type  
    String provider  
    String providerAccountId  
    String refresh_token  "nullable"
    String access_token  "nullable"
    Int expires_at  "nullable"
    String token_type  "nullable"
    String scope  "nullable"
    String id_token  "nullable"
    String session_state  "nullable"
    }
  

  Session {
    String id PK 
    String session_token  
    String user_id  
    DateTime expires  
    }
  

  User {
    String id PK 
    String name  "nullable"
    String email  "nullable"
    DateTime email_verified  "nullable"
    String image  "nullable"
    }
  

  VerificationToken {
    String identifier  
    String token  
    DateTime expires  
    }
  

  Candidate {
    String id PK 
    String first_name  
    String last_name  
    String biography  
    String profile_picture_url  
    String email  
    String address_id  
    Boolean is_rostered  
    }
  

  University {
    String id PK 
    String name  
    Position positions  
    String website  
    }
  

  CallingEntity {
    String id PK 
    String name  
    Region region  
    Variant variant  
    }
  

  District {
    String id PK 
    String name  
    String website  
    Region region  
    }
  

  Admin {
    String id PK 
    String universityId  "nullable"
    }
  

  Member {
    String id PK 
    }
  

  PlacementRequest {
    String id PK 
    Position position  
    PlacementRequestStatus status  
    Classroom classroom  
    String description  
    DateTime startDate  
    Boolean isTenured  
    Boolean isFullTime  
    Decimal salary  
    SocialSecurityContribution socialSecurityContribution  
    HealthCoverage healthCoverage  "nullable"
    HealthPlan healthPlan  "nullable"
    Int monthsOfService  "nullable"
    DateTime createdAt  
    DateTime updatedAt  
    }
  

  Call {
    String id PK 
    CallStatus status  
    }
  

  Grade {
    String id PK 
    String grade  
    }
  

  Subject {
    String id PK 
    String name  
    }
  

  HousingAllowance {
    String id PK 
    HousingAllowanceType type  
    Decimal stipend  "nullable"
    }
  

  Address {
    String id PK 
    String house_number  
    String street  
    String city  
    StateCode state  
    String country  
    String zip_code  
    }
  
    Account o{--|| User : "user"
    Session o{--|| User : "user"
    Candidate o|--|| User : "user"
    Candidate o{--|| Address : "address"
    Candidate o{--|o University : "university"
    Candidate o{--|o District : "district"
    University o{--|| Address : "address"
    University o|--}o Position : "enum:positions"
    University o|--|| Admin : "admin"
    CallingEntity o|--|| Region : "enum:region"
    CallingEntity o|--|| Variant : "enum:variant"
    CallingEntity o{--|| Address : "address"
    CallingEntity o|--|| Admin : "admin"
    CallingEntity o{--|o District : "district"
    District o{--|| Address : "address"
    District o|--|| Region : "enum:region"
    District o|--|| Admin : "admin"
    Admin o{--|| User : "user"
    Member o{--|| User : "user"
    Member o{--|o University : "university"
    Member o{--|o CallingEntity : "callingEntity"
    Member o{--|o District : "district"
    PlacementRequest o|--|| Position : "enum:position"
    PlacementRequest o{--|| CallingEntity : "callingEntity"
    PlacementRequest o{--|| District : "district"
    PlacementRequest o|--|| PlacementRequestStatus : "enum:status"
    PlacementRequest o|--|| Classroom : "enum:classroom"
    PlacementRequest o{--}o Grade : ""
    PlacementRequest o{--}o Subject : ""
    PlacementRequest o|--|| SocialSecurityContribution : "enum:socialSecurityContribution"
    PlacementRequest o|--|o HealthCoverage : "enum:healthCoverage"
    PlacementRequest o|--|o HealthPlan : "enum:healthPlan"
    PlacementRequest o|--|| HousingAllowance : "housingAllowance"
    Call o{--|| PlacementRequest : "placementRequest"
    Call o{--|| Candidate : "candidate"
    Call o|--|| CallStatus : "enum:status"
    Grade o{--}o PlacementRequest : ""
    Subject o{--}o PlacementRequest : ""
    HousingAllowance o|--|| HousingAllowanceType : "enum:type"
    Address o|--|| StateCode : "enum:state"
```
