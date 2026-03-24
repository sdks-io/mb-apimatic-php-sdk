
# Add Staff Request

## Structure

`AddStaffRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstName` | `string` | Required | The staff member first name. You must specify a first name when you add a staff member. | getFirstName(): string | setFirstName(string firstName): void |
| `lastName` | `string` | Required | The staff member last name. You must specify a last name when you add a staff member. | getLastName(): string | setLastName(string lastName): void |
| `email` | `?string` | Optional | The staff member’s email address. | getEmail(): ?string | setEmail(?string email): void |
| `isMale` | `?bool` | Optional | When `true`, indicates that the staff member is male.<br>When `false`, indicates that the staff member is female. | getIsMale(): ?bool | setIsMale(?bool isMale): void |
| `homePhone` | `?string` | Optional | The staff member’s home phone number. | getHomePhone(): ?string | setHomePhone(?string homePhone): void |
| `workPhone` | `?string` | Optional | The staff member’s work phone number. | getWorkPhone(): ?string | setWorkPhone(?string workPhone): void |
| `mobilePhone` | `?string` | Optional | The staff member’s mobile phone number. | getMobilePhone(): ?string | setMobilePhone(?string mobilePhone): void |
| `bio` | `?string` | Optional | The staff member’s biography. This string contains HTML. | getBio(): ?string | setBio(?string bio): void |
| `address` | `?string` | Optional | The first line of the staff member street address. | getAddress(): ?string | setAddress(?string address): void |
| `address2` | `?string` | Optional | The second line of the staff member street address, if needed. | getAddress2(): ?string | setAddress2(?string address2): void |
| `city` | `?string` | Optional | The staff member’s city. | getCity(): ?string | setCity(?string city): void |
| `state` | `?string` | Optional | The staff member’s state. | getState(): ?string | setState(?string state): void |
| `country` | `?string` | Optional | The staff member’s country. | getCountry(): ?string | setCountry(?string country): void |
| `postalCode` | `?string` | Optional | The staff member’s postal code. | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `classAssistant` | `?bool` | Optional | Is the staff an assistant | getClassAssistant(): ?bool | setClassAssistant(?bool classAssistant): void |
| `classAssistant2` | `?bool` | Optional | Is the staff an assistant2 | getClassAssistant2(): ?bool | setClassAssistant2(?bool classAssistant2): void |
| `independentContractor` | `?bool` | Optional | When `true`, indicates that the staff member is an independent contractor.<br>When `false`, indicates that the staff member is not an independent contractor. | getIndependentContractor(): ?bool | setIndependentContractor(?bool independentContractor): void |
| `appointmentInstructor` | `?bool` | Optional | When `true`, indicates that the staff member offers appointments.<br /><br>When `false`, indicates that the staff member does not offer appointments. | getAppointmentInstructor(): ?bool | setAppointmentInstructor(?bool appointmentInstructor): void |
| `alwaysAllowDoubleBooking` | `?bool` | Optional | When `true`, indicates that the staff member can be scheduled for overlapping services.<br /><br>When `false`, indicates that the staff can only be scheduled for one service at a time in any given time-frame. | getAlwaysAllowDoubleBooking(): ?bool | setAlwaysAllowDoubleBooking(?bool alwaysAllowDoubleBooking): void |
| `classTeacher` | `?bool` | Optional | When `true`, indicates that the staff member can teach classes.<br>When `false`, indicates that the staff member cannot teach classes. | getClassTeacher(): ?bool | setClassTeacher(?bool classTeacher): void |
| `employmentStart` | `?DateTime` | Optional | The start date of employment | getEmploymentStart(): ?\DateTime | setEmploymentStart(?\DateTime employmentStart): void |
| `employmentEnd` | `?DateTime` | Optional | The end date of employment | getEmploymentEnd(): ?\DateTime | setEmploymentEnd(?\DateTime employmentEnd): void |
| `sortOrder` | `?int` | Optional | If configured by the business owner, this field determines a staff member’s weight when sorting. Use this field to sort staff members on your interface. | getSortOrder(): ?int | setSortOrder(?int sortOrder): void |
| `providerIDs` | `?(string[])` | Optional | A list of providerIDs for the staff.  In the US it is one per staff and is numeric, otherwise it can be a list and is alpha-numeric<br>for more information see <a href=" https://support.mindbodyonline.com/s/article/204075743-Provider-IDs?language=en_US" target="blank">Provider IDs</a> | getProviderIDs(): ?array | setProviderIDs(?array providerIDs): void |
| `notes` | `?string` | Optional | The staff member private notes. | getNotes(): ?string | setNotes(?string notes): void |
| `empID` | `?string` | Optional | The custom staff ID assigned to the staff member. | getEmpID(): ?string | setEmpID(?string empID): void |

## Example (as JSON)

```json
{
  "FirstName": "FirstName2",
  "LastName": "LastName2",
  "Email": "Email2",
  "IsMale": false,
  "HomePhone": "HomePhone6",
  "WorkPhone": "WorkPhone8",
  "MobilePhone": "MobilePhone2"
}
```

