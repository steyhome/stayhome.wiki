# 1. Working Team

|    Name   |   GitHub  |    rol    |
|-----------|-----------|-----------|
|Jeronimo Gomez|Horizonte4|Developer|
|Laura Marin|lauramarin15|Developer|
|Mateo Cadavid|Mcadavidr2|Developer|

# 2. Product Vision Board

<table>
  <!-- VISION ROW -->
  <tr>
    <th style="width:15%; text-align:left;">Vision</th>
    <td colspan="4">
      StayHome is a web application that provides communication between property owners and potential tenants or buyers, providing services for both short-term and long-term rentals, as well as property sales. StayHome connects property owners with prospective buyers and renters through a practical and intuitive platform that simplifies the processes of renting, buying, and selling real estate. The application enables direct communication between owners, buyers, and tenants, allowing them to make inquiries and receive personalized recommendations based on user preferences.
    </td>
  </tr>

  <!-- HEADER ROW -->
  <tr>
    <th>Target Group</th>
    <th>Needs</th>
    <th>Product</th>
    <th>Business Goals</th>
  </tr>

  <!-- CONTENT ROW -->
  <tr>
    <td>
      Property owners, tenants, and home buyers looking for an easy and reliable way to rent, buy, or sell properties online.
    </td>
    <td>
      • Easy property search<br>
      • Direct communication with owners<br>
      • Trust and transparency<br>
      • Personalized recommendations
    </td>
    <td>
      Web application with property listings, messaging system, filters, and smart recommendations to simplify renting and selling real estate.
    </td>
    <td>
      • Generate revenue through commissions or subscriptions<br>
      • Increase market reach<br>
      • Build a trusted digital real estate platform<br>
      • Improve customer satisfaction
    </td>
  </tr>
</table>

# 3. Requirements Prioritisation (MoSCoW)

|    ID   |   Functionality / Characteristic |    Priority|
|-----------|-----------|-----------|
| FR1    | User Registration (Tenant / Buyer / Property Owner) | Must |
| FR2     | Log In  | Must |
| FR3     | Authentication Validation and Error Handling | Must |
| FR4     | Log Out | Must |
| FR5     | Edit User Profile | Must |
| FR6     | Edit Landlord Profile | Must |
| FR7     | Identity Verification Process | Must |
| FR8     | Mandatory Field Validation | Must |
| FR9     | Password Recovery via Email | Should |
| FR10    | Create Property Listing | Must |
| FR11    | Edit Property Listing | Must |
| FR12    | Delete Property Listing | Must |
| FR13    | Display Complete Property Information | Must |
| FR14    | Categorization by Rental Type | Must |
| FR15    | Property Search | Must |
| FR16    | Filter by Location | Must |
| FR17    | Filter by Price Range | Should |
| FR18    | Filter by Availability Date | Must |
| FR19    | Keyword-Based Search | Should |
| FR20    | Personalized Property Recommendations | Could |
| FR21    | Integrated Chat | Must |
| FR22    | Request Lease | Must |
| FR23    | Request Property Purchase | Must |
| FR24    | Accept or Decline Requests | Must |
| FR25    | Track Request Status | Must |
| FR26    | Request Status Notifications | Should |
| FR27    | Add Property to Wishlist | Should |
| FR28    | Mark Property as Favorite | Should |
| FR29    | View Interaction and Request History | Could |
| NFR1    | Role-Based Access Control (RBAC) | Must |
| NFR2    | Restriction for Unverified Users | Must |
| NFR3    | Compliance with Data Protection Regulations | Must |
| NFR4    | Terms and Conditions & Privacy Policy Acceptance | Must |
| NFR5    | Responsive Design (Desktop & Mobile) | Must |
| NFR6    | Intuitive User Interface | Must |

# 4. Requirements Specification

|    ID   |  Functional Requirement/Gestión de Usuarios |    Priority|
|-----------|-----------|-----------|
| FR1    | The system shall allow users to register as Tenant, Buyer, or Property Owner.| Must|
|FR2     |  The system shall allow users to log in using email and password.|Must|
|FR3     | The system shall validate user credentials and display authentication errors when necessary.|Must|
|FR4     | The system shall allow users to log out.|Must|
|FR5     | The system shall allow users to edit their profile information.|Must|
|FR6     | The system shall allow property owners to complete and edit landlord profile information.|Must|
|FR7     | The system shall provide an identity verification process for users (upload ID document and validation).|Must|
|FR8     | The system shall verify mandatory fields before allowing form submission.|Must|
|FR9     | The system shall allow password recovery via email verification|Should|

|    ID   |  Functional Requirement/Property Management |    Priority|
|-----------|-----------|-----------|
|FR10    | The system shall allow property owners to create property listings.|Must|
|FR11    | The system shall allow property owners to edit property listings.|Must|
|FR12    | The system shall allow property owners to delete property listings.|Must|
|FR13    | The system shall display complete property information including price, location, description, availability, and images .|Must|
|Fr14    | The system shall allow categorization by rental type (short-term / long-term) or sale.|Must|

|    ID   |  Functional Requirement/Search |    Priority|
|-----------|-----------|-----------|
|Fr15    | The system shall allow users to search properties.|Must|
|Fr16    | The system shall allow filtering by location.|Must|
|FR17    | The system shall allow filtering by price range.|Should|
|FR18    | The system shall allow filtering by availability date.|Must|
|FR19    | The system shall allow keyword-based search.|Should|
|FR20    | The system shall provide personalized property recommendations based on user preferences and search history.|Could|

|    ID   |  Functional Requirement/Communication |    Priority|
|-----------|-----------|-----------|
|FR21    | The system shall provide an internal messaging system between users.|Must|
|FR22    | The system shall allow tenants to request a lease.|Must|
|FR23    | The system shall allow buyers to request a property purchase.|Must|
|FR24    | The system shall allow property owners to accept or decline requests|Must|
|FR25    | The system shall allow users to track the status of their requests.|Must|
|FR26    | The system shall notify users when their request status changes.|Should|

|    ID   |  Functional Requirement/User Interaction |    Priority|
|-----------|-----------|-----------|
|FR27    | The system shall allow users to add properties to a wishlist.|Should|
|FR28    | The system shall allow users to mark properties as favorites|Should|
|FR29    | The system shall allow users to view their previous interactions and request history.|Could|

|    ID   |  Non Functional Requirement/Security |    Priority|
|-----------|-----------|-----------|
|NFR1    | The system shall implement role-based access control (RBAC).|Must   | 
|NFR2    | The system shall not allow unverified users to publish listings or initiate financial transactions.|Must|
|NFR3    | The system shall comply with personal data protection regulations (e.g., GDPR / local data protection law)|Must|
|NFR4    | The system shall include clearly defined Terms and Conditions and Privacy Policy accepted during registration.|Must|

|    ID   |  Functional Requirement/Usability |    Priority|
|-----------|-----------|-----------|
|NFR5    | The system shall provide a responsive design for desktop and mobile devices.|Must|
|NFR6    | The system shall provide an intuitive user interface requiring minimal training.|Must|



# 5. Flow Diagram

<img width="1531" height="1222" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/96532b6c-bd9e-4e00-937f-652c91dd27c5" />


# 6. Class Diagram

```mermaid
classDiagram
    %% ====== Identity ======
    class User {
        +email: EmailField
        +phone: CharField
        +registration_date: DateTimeField
        +role() str
    }
    class Client {
        +user: OneToOneField
    }
    class Owner {
        +user: OneToOneField
    }
    User "1" -- "0..1" Client : rol client
    User "1" -- "0..1" Owner : rol owner

    %% ====== Catalog ======
    class Property {
        +owner: ForeignKey
        +title: CharField
        +description: TextField
        +city: CharField
        +address: CharField
        +price: DecimalField
        +listing_type: CharField
        +rooms: IntegerField
        +bathrooms: IntegerField
        +guests_capacity: IntegerField
        +active_listing: BooleanField
    }
    class SavedProperty {
        +user: ForeignKey
        +property_obj: ForeignKey
        +category: CharField
        +category() str
    }
    User "1" --> "0..*" Property : publica
    User "1" --> "0..*" SavedProperty : guarda
    Property "1" --> "0..*" SavedProperty

    %% ====== Transactions ======
    class RentalApplication {
        +client: ForeignKey
        +property: ForeignKey
        +status: CharField
        +desired_start_date: DateField
    }
    class Booking {
        +application: OneToOneField
        +property: ForeignKey
        +client: ForeignKey
        +check_in: DateField
        +check_out: DateField
        +status: CharField
        +nights() int
        +total_price() decimal
    }
    class PurchaseRequest {
        +property: ForeignKey
        +client: ForeignKey
        +status: CharField
    }
    class Contract {
        +application: OneToOneField
        +property: ForeignKey
        +client: ForeignKey
        +type: CharField
        +status: CharField
        +total_value: DecimalField
    }
    Client "1" --> "0..*" RentalApplication : solicita
    Property "1" --> "0..*" RentalApplication
    RentalApplication "1" --> "0..1" Booking : genera
    RentalApplication "1" --> "0..1" Contract : firma
    Client "1" --> "0..*" PurchaseRequest : compra
    Property "1" --> "0..*" PurchaseRequest

    %% ====== Communication ======
    class Conversation {
        +property: ForeignKey
        +buyer: ForeignKey
        +owner: ForeignKey
        +created_at: DateTimeField
        +updated_at: DateTimeField
        +is_participant() bool
    }
    class Message {
        +conversation: ForeignKey
        +sender: ForeignKey
        +content: TextField
        +is_read: BooleanField
    }
    Property "1" --> "0..*" Conversation : sobre
    Conversation "1" --> "0..*" Message : contiene

    %% ====== AI Assistant ======
    class AssistantSession {
        +session_id: UUIDField
        +user: ForeignKey
        +created_at: DateTimeField
        +updated_at: DateTimeField
    }
    class AssistantMessage {
        +session: ForeignKey
        +role: CharField
        +content: TextField
        +created_at: DateTimeField
    }
    User "1" --> "0..*" AssistantSession : conversa con IA
    AssistantSession "1" --> "0..*" AssistantMessage : contiene
```